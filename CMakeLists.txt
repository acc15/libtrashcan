cmake_minimum_required(VERSION 3.16)
project(trashcan VERSION 1.0.1 LANGUAGES C)

option(TRASHCAN_BUILD_EXAMPLE "Build the example application" OFF)

add_subdirectory(src)

if(TRASHCAN_BUILD_EXAMPLE)
	add_executable(example example.c)
	target_link_libraries(example PRIVATE trashcan)
endif()
