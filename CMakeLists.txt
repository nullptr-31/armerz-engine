cmake_minimum_required(VERSION 4.2)
project(armerz-engine
    VERSION 0.0.1
    DESCRIPTION "High-performance packet-processing engine for Armerz"
    LANGUAGES CXX
)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_subdirectory(runtime)
