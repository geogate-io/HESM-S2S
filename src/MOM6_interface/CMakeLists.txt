cmake_minimum_required(VERSION 3.19)
project(mom6 LANGUAGES Fortran)

# GNU Compiler options
set(CMAKE_Fortran_FLAGS "${CMAKE_Fortran_FLAGS} -g -fbacktrace")
set(CMAKE_Fortran_FLAGS "${CMAKE_Fortran_FLAGS} -fdefault-real-8 -fdefault-double-8")
set(CMAKE_Fortran_FLAGS "${CMAKE_Fortran_FLAGS} -Waliasing -fcray-pointer -fconvert=big-endian -ffree-line-length-none -fno-range-check -fbacktrace")
set(CMAKE_Fortran_FLAGS "${CMAKE_Fortran_FLAGS} -I$ENV{fms_ROOT}/include_r8")
set(CMAKE_Fortran_FLAGS_RELEASE "-O2")
list(APPEND MOM6_SHARE_DEFS "CPRGNU")

include("mom6_files.cmake")
list(APPEND CMAKE_MODULE_PATH ${CMAKE_CURRENT_SOURCE_DIR}/cmake)

# Find NetCDF
if(NOT NetCDF_FOUND)
  find_package(NetCDF REQUIRED C Fortran)
endif()

# Find ESMF
if(NOT ESMF_FOUND)
  find_package(ESMF 8.6.0 REQUIRED)
endif()

# --- stochastic physics (NOAA-PSL), for ocean ensemble perturbation ------
# Built here, not as its own ESMX component: FMS arrives as a prebuilt
# external with no CMake `fms` target for the library's own CMakeLists.
# Only the 11 ocean-path sources; the cellular-automata and land files are
# atmosphere-side and unreachable from MOM6.
# INTERNAL_FILE_NML is deliberately NOT defined -- without it the library
# opens input.nml itself, which is what HESM needs (UFS defines it because
# FV3 pre-loads the namelist).
set(SP_DIR ${CMAKE_CURRENT_SOURCE_DIR}/../stochastic_physics)
set(stochastic_physics_src_files
  ${SP_DIR}/kinddef.F90
  ${SP_DIR}/mpi_wrapper.F90
  ${SP_DIR}/mersenne_twister.F90
  ${SP_DIR}/stochy_namelist_def.F90
  ${SP_DIR}/compns_stochy.F90
  ${SP_DIR}/stochy_internal_state_mod.F90
  ${SP_DIR}/spectral_transforms.F90
  ${SP_DIR}/stochy_patterngenerator.F90
  ${SP_DIR}/stochy_data_mod.F90
  ${SP_DIR}/get_stochy_pattern.F90
  ${SP_DIR}/stochastic_physics.F90
)
# OBJECT so the objects land inside libmom6.a: esmxBuild names
# `libraries: mom6`, so a separate archive never reaches the final link.
add_library(stochastic_physics OBJECT ${stochastic_physics_src_files})
# Use standard dgemm, not ESMF's esmf_dgemm wrapper -- this ESMF is built
# against external OpenBLAS and does not provide it. BLAS is linked on the
# ESMX component line (see build.sh).
target_compile_definitions(stochastic_physics PRIVATE CESMCOUPLED)
set_target_properties(stochastic_physics PROPERTIES
                      Fortran_MODULE_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}/mod_sp)
target_include_directories(stochastic_physics PUBLIC
                           $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}/mod_sp>)
target_include_directories(stochastic_physics PRIVATE ${NetCDF_Fortran_INCLUDE_DIRS})
target_link_libraries(stochastic_physics PUBLIC fms_r8 NetCDF::NetCDF_Fortran)

# Core model
add_library(mom6_obj OBJECT ${mom6_src_files})
set_target_properties(mom6_obj PROPERTIES Fortran_MODULE_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}/mod)
target_include_directories(mom6_obj PUBLIC $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}/mod>)
target_include_directories(mom6_obj PUBLIC $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/MOM6/config_src/memory/dynamic_nonsymmetric>)
target_include_directories(mom6_obj PUBLIC $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/MOM6/src/framework>)
target_include_directories(mom6_obj PRIVATE ${NetCDF_Fortran_INCLUDE_DIRS})
target_link_libraries(mom6_obj PUBLIC fms_r8 esmf NetCDF::NetCDF_Fortran)
target_include_directories(mom6_obj PUBLIC $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}/mod_sp>)
add_dependencies(mom6_obj stochastic_physics)

# NUOPC cap
add_library(mom6_nuopc_obj OBJECT ${mom6_nuopc_src_files})
set_target_properties(mom6_nuopc_obj PROPERTIES Fortran_MODULE_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}/mod)
target_include_directories(mom6_nuopc_obj PUBLIC $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}/mod>)
target_include_directories(mom6_nuopc_obj PUBLIC $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/MOM6/config_src/memory/dynamic_nonsymmetric>)
target_include_directories(mom6_nuopc_obj PUBLIC $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/shared>)
target_compile_definitions(mom6_nuopc_obj PRIVATE ${MOM6_SHARE_DEFS})
target_include_directories(mom6_nuopc_obj PRIVATE ${ESMF_F90COMPILEPATHS})
target_link_libraries(mom6_nuopc_obj PUBLIC mom6_obj fms_r8 esmf)
target_include_directories(mom6_nuopc_obj PUBLIC $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}/mod_sp>)
add_dependencies(mom6_nuopc_obj stochastic_physics)

# Create dummy source to prevent No SOURCES given to target error
file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/mom6_dummy.F90" "subroutine mom6_dummy()\nend subroutine mom6_dummy\n")
set(mom6_src_files "${CMAKE_CURRENT_BINARY_DIR}/mom6_dummy.F90")

# Define static library that has model and NUOPC cap
add_library(mom6 STATIC ${mom6_src_files} $<TARGET_OBJECTS:stochastic_physics>)
target_include_directories(mom6 PUBLIC $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}/mod_sp>)
add_dependencies(mom6 stochastic_physics)
target_link_libraries(mom6 PRIVATE mom6_obj mom6_nuopc_obj)
target_include_directories(mom6 PUBLIC $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}/mod>)

# Export/Install targets
# `stochastic_physics` is in this list because mom6_obj and
# mom6_nuopc_obj link it PUBLIC: CMake refuses to export a target whose
# public dependency is not itself exported --
#   install(EXPORT "mom6-config" ...) includes target "mom6_obj" which
#   requires target "stochastic_physics" that is not in any export set.
# Adding it here is the fix; dropping the link to PRIVATE is not, because
# MOM_stochastics' module files have to stay visible to the NUOPC cap.
install(
  TARGETS mom6 mom6_obj mom6_nuopc_obj
  EXPORT  mom6-config
  RUNTIME DESTINATION bin
  LIBRARY DESTINATION lib
  ARCHIVE DESTINATION lib
  COMPONENT Library
)

install(DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}/mod DESTINATION ${CMAKE_INSTALL_PREFIX})
install(DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}/mod_sp/ DESTINATION ${CMAKE_INSTALL_PREFIX}/mod)

install(
  EXPORT mom6-config
  DESTINATION lib/cmake
)
