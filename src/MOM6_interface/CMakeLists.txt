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
#
# BUILT HERE rather than as its own ESMX component. FMS reaches this build
# as a PREBUILT EXTERNAL (`link_paths`/`fms_r8` in esmxBuild.yaml, which
# build.sh generates) and there is no CMake `fms` target, so the library's
# own CMakeLists -- which does `add_dependencies(stochastic_physics fms)`
# -- cannot be used as-is. `mom6_obj` already names `stochastic_physics` in
# its link line, so defining the target here is all that was missing.
#
# ONLY THE OCEAN PATH IS COMPILED. The library also ships cellular-automata
# and land-perturbation sources (cellular_automata_*, update_ca,
# lndp_apply_perts, and random_numbers, which only they use); those are
# atmosphere-side, pull CCPP-shaped dependencies this build has not got,
# and nothing MOM6 calls reaches them. Verified by following `use` chains
# from stochastic_physics.F90: the ocean entry points need exactly the
# eleven files below, plus FMS (mpp_mod, mpp_domains_mod, constants_mod)
# and NetCDF, both of which mom6_obj already has.
#
# **INTERNAL_FILE_NML IS DELIBERATELY NOT DEFINED, and this is the whole
# reason the library works outside UFS.** compns_stochy.F90 reads:
#       #ifdef INTERNAL_FILE_NML
#             read(input_nml_file, nml=nam_stochy)     <- host pre-loads it
#       #else
#             open (unit=nlunit, file=fn_nml, ...)     <- opens input.nml
#       #endif
# UFS defines it because FV3 slurps input.nml into a string first. HESM has
# no FV3, so leaving it undefined is what lets the library read input.nml
# itself. Defining it here would make every namelist read come back empty
# -- silently, with every perturbation amplitude defaulting to off.
#
# Precision comes from this directory's CMAKE_Fortran_FLAGS
# (-fdefault-real-8 -fdefault-double-8), which is what the library's own
# CMakeLists sets for the GNU 64-bit branch, so the two agree.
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
# OBJECT, not STATIC, and this is load-bearing. esmxBuild.yaml names
# `libraries: mom6`, so the final link only ever sees libmom6.a; a
# separate libstochastic_physics.a compiles cleanly and then fails at
# link with `undefined reference to __stochy_data_mod_MOD_stoch_restfile`.
# As an OBJECT library its objects are folded into libmom6.a below.
add_library(stochastic_physics OBJECT ${stochastic_physics_src_files})
# CESMCOUPLED selects the BLAS, and NOTHING ELSE -- it appears in exactly
# one of the eleven files (spectral_transforms.F90) and switches
#       #ifdef CESMCOUPLED
#             call dgemm(...)        <- standard BLAS
#       #else
#             call esmf_dgemm(...)   <- ESMF's own wrapper
# with identical arguments either way.
#
# We need the standard one. ESMF only provides `esmf_dgemm` when built
# against its BUNDLED LAPACK; this spack ESMF 8.9.0 was built against
# external OpenBLAS (esmf.mk: ESMF_F90LINKLIBS=-lopenblas), so the symbol
# does not exist and the link fails with `undefined reference to
# esmf_dgemm_`. Defining this and linking OpenBLAS directly is the fix --
# the same OpenBLAS ESMF itself already pulls in, so no new dependency.
target_compile_definitions(stochastic_physics PRIVATE CESMCOUPLED)
find_library(OPENBLAS_LIBRARY NAMES openblas
             HINTS ENV LD_LIBRARY_PATH
             PATHS /glade/u/apps/casper/25.10/spack/opt/spack/openblas/0.3.30/gcc/12.5.0/fuz7/lib)
if(NOT OPENBLAS_LIBRARY)
  message(FATAL_ERROR "openblas not found: stochastic_physics' spectral "
                      "transforms need dgemm. ESMF links -lopenblas itself, "
                      "so check esmf.mk's ESMF_F90LINKPATHS for its location.")
endif()
message(STATUS "stochastic_physics BLAS: ${OPENBLAS_LIBRARY}")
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
target_link_libraries(mom6 PUBLIC ${OPENBLAS_LIBRARY})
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
