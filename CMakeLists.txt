cmake_minimum_required(VERSION 3.22)
project(mandos LANGUAGES CXX)

if(SKBUILD)
  set(CMAKE_PROJECT_VERSION ${SKBUILD_PROJECT_VERSION})
endif()

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# CXX Standard
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED true)

# Make visibility hidden by default, as in Windows. Its the recommended way to
# separate private and public API https://www.youtube.com/watch?v=m0DwB4OvDXk
set(CMAKE_CXX_VISIBILITY_PRESET hidden)
set(CMAKE_VISIBILITY_INLINES_HIDDEN YES)

include(GenerateExportHeader)

# Set output directories for libraries, archives and binaries
include(GNUInstallDirs)
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)
set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)

enable_testing()

find_package(GTest)
include(GoogleTest)
add_executable(wasm_test test.cpp)
target_link_libraries(wasm_test PUBLIC gtest::gtest)
target_link_options(wasm_test PUBLIC -sSINGLE_FILE=1)

target_link_options(
  wasm_test
  PRIVATE
  -fexceptions
  -sNO_DISABLE_EXCEPTION_CATCHING
  -sEXPORT_EXCEPTION_HANDLING_HELPERS
  -sLLD_REPORT_UNDEFINED
  -sEXIT_RUNTIME
  -sENVIRONMENT="node")
