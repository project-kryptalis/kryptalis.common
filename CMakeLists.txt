cmake_minimum_required(VERSION 4.0)
project(kryptalis.common VERSION 0.1.0)

file(GLOB_RECURSE SOURCE_FILES CONFIGURE_DEPENDS
        "src/*.cpp"
        "src/*.hpp"
)

add_library(kryptalis.common SHARED ${SOURCE_FILES})
add_library(kryptalis::common ALIAS kryptalis.common)

set_target_properties(kryptalis.common PROPERTIES
        CXX_STANDARD 26
        CXX_STANDARD_REQUIRED YES
        CXX_EXTENSIONS NO
)

target_include_directories(kryptalis.common
        PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/src>
)