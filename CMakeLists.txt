cmake_minimum_required ( VERSION 3.1.0...4.0.0 )

project ( RTWeekend LANGUAGES CXX )

# Set to C++11
set ( CMAKE_CXX_STANDARD          11 )
set ( CMAKE_CXX_STANDARD_REQUIRED ON )
set ( CMAKE_CXX_EXTENSIONS        OFF )

set ( SOURCE_ONE_WEEKEND
    src/one_weekend/main.cpp
    src/one_weekend/color.cpp
    src/one_weekend/hittable_list.cpp
    src/one_weekend/sphere.cpp
    src/one_weekend/camera.cpp
    src/one_weekend/material.cpp
)