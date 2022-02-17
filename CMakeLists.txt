cmake_minimum_required(VERSION 3.19)
project(libnetclock)

set(CMAKE_CXX_STANDARD 17)
set(Boost_USE_STATIC_LIBS ON)

find_package(Boost REQUIRED COMPONENTS system program_options)
include_directories(${Boost_INCLUDE_DIRS})

add_library(netclock SHARED netclock.cpp)
set_target_properties(netclock PROPERTIES PUBLIC_HEADER "netclock.h")
target_link_libraries(netclock pthread Boost::system)

add_library(netclock-static STATIC netclock.cpp)
set_target_properties(netclock-static  PROPERTIES LINK_SEARCH_START_STATIC ON)
set_target_properties(netclock-static  PROPERTIES LINK_SEARCH_END_STATIC ON)
set_target_properties(netclock-static PROPERTIES PUBLIC_HEADER "netclock.h")
target_link_options(netclock-static PRIVATE -static-libgcc -static-libstdc++ -static)
target_link_libraries(netclock-static pthread Boost::system)



add_executable(example example.cpp)
target_link_libraries(example netclock)

INSTALL(TARGETS netclock netclock-static PUBLIC_HEADER)

