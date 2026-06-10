# 3. Require CMake 3.12 or later
cmake_minimum_required(VERSION 3.12)

# 4. Prefer modern OpenGL (GLVND) over legacy, silencing the warning
cmake_policy(SET CMP0072 NEW)

project(Project_00_glfw C CXX)

# 1. Check if GLFW_SOURCE_DIR is defined; if not, define it dynamically.
# Since Project_00 is in glfw-master/OwnProjects/Project_00, 
# "glfw-master" is two directories up from the current source dir.
if(NOT DEFINED GLFW_SOURCE_DIR)
    set(GLFW_SOURCE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../..")
    message(STATUS "GLFW_SOURCE_DIR not defined. Set to: ${GLFW_SOURCE_DIR}")
endif()

message("Source of application:  ${CMAKE_CURRENT_SOURCE_DIR}")
message("Subproject name:  ${PROJECT_NAME}")

# Output directories
set(CMAKE_BINARY_DIR "${CMAKE_CURRENT_SOURCE_DIR}/bin")
set(EXECUTABLE_OUTPUT_PATH ${CMAKE_BINARY_DIR})

# C++ Standard
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED TRUE)
set(CMAKE_BUILD_TYPE Release)

# Define shared deps directory using the GLFW_SOURCE_DIR
set(SHARED_DEPS_DIR "${GLFW_SOURCE_DIR}/deps")

# Workaround for the MS CRT
if (MSVC OR CMAKE_C_SIMULATE_ID STREQUAL "MSVC")
    add_definitions(-D_CRT_SECURE_NO_WARNINGS)
endif()

if (WIN32)
    set(ICON ../glfw.rc)
elseif (APPLE)
    set(ICON ../glfw.icns)
endif()

# Find OpenGL
find_package(OpenGL REQUIRED)

# ==========================================================
# GLAD / GL.C FLEXIBILITY LOGIC
# ==========================================================
set(GLAD_SOURCE "")
if (EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/glad.c")
    set(GLAD_SOURCE "glad.c")
    message(STATUS "Found glad.c at root.")
elseif (EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/src/gl.c")
    set(GLAD_SOURCE "src/gl.c")
    message(STATUS "Found gl.c in src/ directory.")
else()
    message(FATAL_ERROR "Could not find either glad.c or src/gl.c!")
endif()

# Explicitly assign your gl.h inside deps so it shows up in your IDE/targets
set(GLAD_GL "${SHARED_DEPS_DIR}/glad/gl.h")

# Gather sources
file(GLOB SOURCES "*.cpp")
file(GLOB HEADERS "*.h" "include/glad/*.h")
file(GLOB SHADERS "*.vert" "*.frag" "*.vs" "*.fs")

# Create executable
add_executable(${PROJECT_NAME} WIN32 MACOSX_BUNDLE 
    ${HEADERS} ${SOURCES} ${GLAD_SOURCE} ${SHADERS} ${ICON} ${GLAD_GL}
)

# Set include directories specific to this target
target_include_directories(${PROJECT_NAME} PRIVATE
    "${CMAKE_CURRENT_SOURCE_DIR}/include"
    "${SHARED_DEPS_DIR}"
)

# Link Libraries (Modern CMake approach)
target_link_libraries(${PROJECT_NAME} PRIVATE glfw OpenGL::GL)

if (MATH_LIBRARY)
    target_link_libraries(${PROJECT_NAME} PRIVATE "${MATH_LIBRARY}")
endif()

if (WIN32)
    target_link_options(${PROJECT_NAME} PRIVATE -mconsole -mwindows)
endif()

message("\nBuild mode test is: ${CMAKE_BUILD_TYPE}")
message("Build C++ standard is: ${CMAKE_CXX_STANDARD}\n")