cmake_minimum_required(VERSION 3.16)
project(trashcan VERSION 1.0.1 LANGUAGES C)

option(TRASHCAN_BUILD_EXAMPLE "Build the example application" OFF)

add_library(trashcan STATIC src/trashcan.c)
target_include_directories(trashcan PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/src)

set_target_properties(trashcan PROPERTIES
	C_STANDARD 11
	C_STANDARD_REQUIRED ON
	POSITION_INDEPENDENT_CODE ON)

if(APPLE)
	find_library(COCOA Cocoa)
	find_library(COREFOUNDATION CoreFoundation)
	if(NOT COCOA OR NOT COREFOUNDATION)
		message(FATAL_ERROR "Cocoa and CoreFoundation are required on macOS")
	endif()
	target_link_libraries(trashcan PUBLIC ${COCOA} ${COREFOUNDATION})
endif()

if(TRASHCAN_BUILD_EXAMPLE)
	add_executable(example example.c)
	target_link_libraries(example PRIVATE trashcan)
	# Keep the executable at the build root for single- and multi-config generators.
	set_target_properties(example PROPERTIES
		RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/$<0:>")
endif()
