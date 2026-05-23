cmake_minimum_required(VERSION 3.10.0)
project(nina VERSION 0.1.0 LANGUAGES C CXX)

# Set C++ standard
set(CMAKE_CXX_STANDARD 26)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Wextra -Wpedantic")

# Add source files
file(GLOB SOURCES "src/*.cpp")
# Add executable target
add_executable(nina ${SOURCES})