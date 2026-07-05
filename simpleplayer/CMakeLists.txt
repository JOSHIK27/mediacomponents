cmake_minimum_required(VERSION 4.3.4)
project(simpleplayer VERSION 1.0)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_OBJCXX_STANDARD_REQUIRED True)

find_package(PkgConfig REQUIRED)

pkg_check_modules(FFMPEG REQUIRED libavcodec libavformat libavutil libswscale)

add_executable(simpleplayer src/main.cpp)

target_include_directories(simpleplayer PRIVATE ${FFMPEG_INCLUDE_DIRS})
target_link_libraries(simpleplayer PRIVATE ${FFMPEG_LIBRARIES})
target_link_directories(simpleplayer PRIVATE ${FFMPEG_LIBRARY_DIRS})
