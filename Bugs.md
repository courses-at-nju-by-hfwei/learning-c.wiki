## Bugs

### Memory Errors
Memory errors can be divided into two categories,
[temporal and spatial](http://www.reactive-systems.com/c-runtime-errors.html).

Spatial memory errors: an address access occurs outside the bounds of the intended target
- Invalid array index
- Buffer overrun
- Invalid pointer

Temporal memory errors: memory is accessed after it has been recycled
- Heap error: Accessing `*p` when `p` points to a chunk of heap-allocated memory which has been previously deallocated via the `free()` function.
- Stack error: Accessing `*p` when `p` points to a local variable of a function `f()` after `f()` has returned.

### Uninitialized Data Access

### Memory Leak

