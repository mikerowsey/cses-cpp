cmake_minimum_required(VERSION 3.25)

project(
    CSES
    VERSION 1.0.0
    DESCRIPTION "CSES Problem Set Solutions in C++"
    LANGUAGES CXX
)

# ---------------------------------------------------------------------------
# Global settings
# ---------------------------------------------------------------------------

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Generate compile_commands.json for clangd
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# ---------------------------------------------------------------------------
# Common project options
# ---------------------------------------------------------------------------

add_library(project_options INTERFACE)

target_compile_options(project_options INTERFACE
    -Wall
    -Wextra
    -Wpedantic
)

# ---------------------------------------------------------------------------
# Project layout
# ---------------------------------------------------------------------------

add_subdirectory(problems)
