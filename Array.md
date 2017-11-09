## Tutorials on Arrays
- [Arrays](http://www.cplusplus.com/doc/tutorial/arrays/)
- [Arrays in C](https://www.cs.swarthmore.edu/~newhall/unixhelp/C_arrays.html)


## Declaration

### [Statically Declared Arrays](https://www.cs.swarthmore.edu/~newhall/unixhelp/C_arrays.html#static)
- `int foo[5];`

These are arrays whose number of dimensions and their size are *known at compile time*.
Array bucket values are stored in contiguous memory locations 
(thus pointer arithmetic can be used to iterate over the bucket values),
and 2D arrays are allocated in row-major order. 

Statically declared arrays can be declared as either *global or local variables*.

### [Dynamically Allocated Arrays](https://www.cs.swarthmore.edu/~newhall/unixhelp/C_arrays.html#dynamic)
- `int *p_array = (int *)malloc(sizeof(int)*50);`

Dynamically allocated arrays are allocated *on the heap at run time*.
The heap space can be assigned to *global or local pointer variables*
that store the address of the allocated heap space (point to the first bucket).

To dynamically allocate space, use calls to `malloc` passing in the total number of bytes to allocate 
(always use the `sizeof` to get the size of a specific type).
A single call to `malloc` allocates a contiguous chunk of heap space of the passed size.

### [Variable Length Array (VLA)]()

- [malloced array VS. variable-length-array](https://stackoverflow.com/a/16672438/1833118)

  - You can `free()` a malloced array, but you can't `free()` an VLA 
    (although it goes out of scope and ceases to exist once the enclosing block is left). 
    In technical jargon, they have different *storage duration*: *allocated* for `malloc` versus *automatic* for VLAs.
  - Although C has no concept of a stack, many implementation allocate an VLA from the *stack*, while `malloc` allocates from the *heap*.
  - malloced memory can be changed in size with `realloc()`, while VLAs can't. 

### Multi-dimentional Arrays

- [How do I work with dynamic multi-dimensional arrays in C?](https://stackoverflow.com/a/12805980/1833118)

Since C99, C has 2D arrays with *dynamical bounds*. 

```
int array[m][n];  // then initialize it
```

If you want to avoid that such beast are allocated on the stack (which you should), you can allocate them easily in one go as the following:

```
int (*array)[n] = malloc( sizeof(int[m][n]) );	// allocated on the heap
array[i][j]  // for access
free(array)  // don't forget
```

- [Using `int **array` to allocate a 2D int array](https://stackoverflow.com/a/9381822/1833118)

```
int **array = (int**) malloc (nrows *sizeof(int*));

for (int i = 0; i < nrows; ++i)
    array[i] = (int*) malloc( ncols * sizeof(int) );
```

## Initialization
- `int foo[5] = {1, 2, 3, 4, 5};`
- `int foo[5] = {0};`
- `int foo[] = {1, 2, 3, 4, 5};`

## Input

```
for (int i = 0; i < LEN; i++)
    cin >> keywords[i];
```

## Output

## Cases

- `string keywords[NUM];`: `string` array
- [`#define len(arr) sizeof(arr) / sizeof(*arr)`](https://stackoverflow.com/a/4162948/1833118): length of array

