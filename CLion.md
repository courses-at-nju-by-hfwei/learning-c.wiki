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

## CMakeLists.txt in Clion

- [CLion: Enabling `<math.h>` for C projects](https://intellij-support.jetbrains.com/hc/en-us/community/posts/206607085-CLion-Enabling-math-h-for-C-projects)

Add the lib (`m`) to your targe (e.g., math-test):

```
target_link_libraries(math-test m)
```
