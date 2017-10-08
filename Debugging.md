## Theory

- [How Does a Debugger Work? @ stackoverflow](https://stackoverflow.com/a/216837/1833118)

## Principles

## Debugger

### [Debugging in Clion](https://blog.jetbrains.com/clion/2015/05/debug-clion/)

#### [Breakpoints](https://www.jetbrains.com/help/clion/types-of-breakpoints.html)
- Line breakpoint
Line breakpoints are triggered when the program reaches the specified line of source code,
*before* it is executed.
- Conditional breakpoint
- Exception breakpoint
Exception breakpoints are triggered when the specified exception is thrown or caught,
depending on settings.

#### Watches
#### Evaluating Expressions
#### [Stepping Commands](https://www.jetbrains.com/help/idea/stepping-through-the-program.html)
- Step Into (`F7`)
- Step Over (`F8`)
- Force Step Into (``): step into a method of a class not to be stepped into
- Force Step Over (``): jump over the method call ignoring the breakpoints on the way
- Force Run to Cursor (``): jump to the cursor position ignoring existing breakpoints on the way

### [Debugging with GDB](https://www.cprogramming.com/gdbtutorial.html)

### [Debugging in XCode](https://www.bignerdranch.com/blog/xcode-breakpoint-wizardry/)

## Tools
- [Static analysis tools for security (David A. Wheeler)](https://www.dwheeler.com/essays/static-analysis-tools.html)
- [awesome-cpp#debug](https://github.com/fffaraz/awesome-cpp#debug)
- [Clang Static Analyzer](https://clang-analyzer.llvm.org/)
- [Clion Code Analysis](https://www.jetbrains.com/help/clion/code-analysis.html)
- [Cppcheck](http://cppcheck.sourceforge.net/)

  It has a plugin for Clion.
- [Valgrind](http://valgrind.org/)

  The `valgrind` program can be used to detect some (but not all) common errors in C programs
  that use pointers and dynamic storage allocation.`
  - [Valgrind in Clion](https://startupnextdoor.com/how-to-run-valgrind-in-clion-for-c-and-c-programs/)
  - [Using Valgrind to Find Memory Leaks and Invalid Memory Use](https://www.cprogramming.com/debugging/valgrind.html)
- [Reactis](http://www.reactive-systems.com/c-runtime-errors.html)

  The runtime errors detected by Reactis for C include:

  - **Overflow** Numeric calculations which produce a result too large to represent.
  - **Divide by Zero** Dividing a numeric value by zero.
  - **Invalid Shift** Shifting an integer value by an amount which produces an undefined result according to the C standard.
  - **Memory Errors** Accessing an invalid memory region in a way which produces an undefined result, such as accessing an array outside its bounds or accessing heap-allocated memory after the memory has been freed.
  - **Uninitialized Data Access** Accessing memory before the memory has been initialized, so that the result of the access is undefined under C semantics.
