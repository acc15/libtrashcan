add_library(trashcan STATIC trashcan.c)
target_include_directories(trashcan PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})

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
