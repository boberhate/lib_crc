cmake_minimum_required(VERSION 4.0)

project(lib_crc VERSION 1.0.0)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(SOURCE_FILES main.cpp)

include_directories(include)

add_executable(lib_crc ${SOURCE_FILES})
