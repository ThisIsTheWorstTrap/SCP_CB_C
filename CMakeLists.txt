cmake_minimum_required(VERSION 3.15)

project(scp_remake LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

#raylib build options
set(BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
set(BUILD_SHARED_LIBS OFF CACHE BOOL "" FORCE)

set(CUSTOMIZE_BUILD ON CACHE BOOL "" FORCE)

set(SUPPORT_FILEFORMAT_PNG  ON CACHE BOOL "" FORCE)
set(SUPPORT_FILEFORMAT_JPG  ON CACHE BOOL "" FORCE)
set(SUPPORT_FILEFORMAT_GLTF ON CACHE BOOL "" FORCE)
set(SUPPORT_FILEFORMAT_WAV  ON CACHE BOOL "" FORCE)
set(SUPPORT_FILEFORMAT_OGG  ON CACHE BOOL "" FORCE)
set(SUPPORT_FILEFORMAT_MP3  ON CACHE BOOL "" FORCE)

set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY ${CMAKE_SOURCE_DIR}/lib)

add_subdirectory(lib/raylib)

add_executable(${PROJECT_NAME}
    main.cpp
    model_viewer/model_viewer.cpp
    map_system/map.cpp
    map_system/rooms.cpp
    engine/core/math/math.cpp
    engine/renderer/Renderer.cpp
    engine/renderer/RaylibRenderer.cpp
    engine/input/Input.cpp
    engine/input/RaylibInput.cpp
)

target_include_directories(${PROJECT_NAME}
    PRIVATE
        ${CMAKE_SOURCE_DIR}
)

target_link_libraries(${PROJECT_NAME}
    PRIVATE
        raylib
)

target_compile_options(${PROJECT_NAME} PRIVATE -Wall -Wextra -Wpedantic)