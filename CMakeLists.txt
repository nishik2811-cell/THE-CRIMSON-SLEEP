cmake_minimum_required(VERSION 3.16)
project(TheCrimsonSleep CXX)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# SFML 3 (Graphics, Window, System, Audio)
find_package(SFML 3 COMPONENTS Graphics Window System Audio REQUIRED)

file(GLOB SOURCES "${CMAKE_SOURCE_DIR}/src/*.cpp")
add_executable(crimson_sleep ${SOURCES})
target_include_directories(crimson_sleep PRIVATE "${CMAKE_SOURCE_DIR}/src")
target_link_libraries(crimson_sleep PRIVATE SFML::Graphics SFML::Window SFML::System SFML::Audio)

add_executable(ds_tests tests/ds_tests.cpp)
target_include_directories(ds_tests PRIVATE "${CMAKE_SOURCE_DIR}/src")

enable_testing()
add_test(NAME ds_tests COMMAND ds_tests)

# Run the game from a folder that contains assets/
add_custom_command(TARGET crimson_sleep POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_directory "${CMAKE_SOURCE_DIR}/assets" "$<TARGET_FILE_DIR:crimson_sleep>/assets")
