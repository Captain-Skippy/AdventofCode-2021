cmake_minimum_required(VERSION 3.15)
project(AdventOfCode2021 LANGUAGES CXX)

add_executable(CrabSubmarines CrabSubmarines/CrabSubmarines.cpp)
add_executable(Lanternfish Lanternfish/Lanternfish.cpp)
target_compile_features(CrabSubmarines PRIVATE cxx_std_11)
target_compile_features(Lanternfish PRIVATE cxx_std_11)
