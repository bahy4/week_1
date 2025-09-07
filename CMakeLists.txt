cmake_minimum_required(VERSION 3.20)
set(CMAKE_CXX_COMPILER "/usr/bin/g++")
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED True)
set(MAIN_SOURCES main.cpp)

project(week1 LANGUAGES CXX)

add_executable(week1 ${MAIN_SOURCES})

