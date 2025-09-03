cmake_minimum_required(VERSION 3.12)
project(graph_toolkit CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_executable(graph_toolkit
    src/main.cpp
)

target_include_directories(graph_toolkit PRIVATE include)
