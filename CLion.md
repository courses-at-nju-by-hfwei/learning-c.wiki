## Installation
- [Homepage of CLion](https://www.jetbrains.com/clion/)

## Configuration
- [Quick Tutorial on Configuring CLion on Windows](https://www.jetbrains.com/help/clion/quick-tutorial-on-configuring-clion-on-windows.html)

  - [Cygwin](https://cygwin.com/install.html): install `gcc-g++`, `gcc-core`, and `make` packages

## New Projects

- [Create a C project with CLion](https://stackoverflow.com/a/41431893/1833118)

`CMakeLists.txt:`

```
cmake_minimum_required(VERSION 3.5)
project(learning_c_cplusplus)

set(CMAKE_C_STANDARD 99)
set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -Wall")

add_executable(josephus problems/josephus.c)
```
