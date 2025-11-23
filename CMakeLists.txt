cmake_minimum_required(VERSION 3.14)
project(ShaderView VERSION 0.1 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(FetchContent)

FetchContent_Declare(
  glfw
  GIT_REPOSITORY https://github.com/glfw/glfw.git
  GIT_TAG latest
)
FetchContent_MakeAvailable(glfw)

FetchContent_Declare(
  glad
  GIT_REPOSITORY https://github.com/Dav1dde/glad.git
  GIT_TAG master
)
FetchContent_GetProperties(glad)
if(NOT glad_POPULATED)
  FetchContent_Populate(glad)
  add_subdirectory(${glad_SOURCE_DIR} ${glad_BINARY_DIR})
endif()

find_package(OpenGL REQUIRED)

add_executable(ShaderView
  src/main.cpp
)

target_include_directories(ShaderView PRIVATE ${glad_SOURCE_DIR}/include)
target_link_libraries(ShaderView PRIVATE glad glfw ${OPENGL_gl_LIBRARY})

if (MSVC)
  target_compile_definitions(ShaderView PRIVATE "_CRT_SECURE_NO_WARNINGS")
endif()

install(TARGETS ShaderView RUNTIME DESTINATION bin)
