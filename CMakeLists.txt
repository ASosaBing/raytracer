cmake_minimum_required(VERSION 3.16)
project(Raytracer)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)




add_library(project_headers INTERFACE)
target_include_directories(project_headers INTERFACE "${CMAKE_CURRENT_SOURCE_DIR}/include")



add_subdirectory(src)
