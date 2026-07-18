cmake_minimum_required(VERSION 3.16)
project(SofiaChessEngine LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_executable(sofia
    main.cpp
    chess.h
    init.cpp
    bitboards.cpp
    hashkeys.cpp
    board.cpp
    data.cpp
    attack.cpp
    io.cpp
    moveGen.cpp
    validate.cpp
    MakeMove.cpp
    perft.cpp
    search.cpp
    misc.cpp
    pvtable.cpp
    evaluate.cpp
    uci.cpp
)

if(MSVC)
    target_compile_options(sofia PRIVATE /W4)
else()
    target_compile_options(sofia PRIVATE -Wall -Wextra -Wpedantic)
endif()
