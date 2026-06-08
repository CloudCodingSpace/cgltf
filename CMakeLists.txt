cmake_minimum_required(VERSION 3.30.0)
cmake_policy(SET CMP0069 NEW)
project(cgltf)

add_library(cgltf src.c)
target_include_directories(cgltf PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}/include")