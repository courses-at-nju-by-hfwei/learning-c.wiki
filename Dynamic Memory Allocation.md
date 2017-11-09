## `malloc`

- [Difference between `<stdlib.h>` and `<malloc.h>` @ stackoverflow](https://stackoverflow.com/a/12973361/1833118)

The `<malloc.h>` header is deprecated.

- [What is the default value after `malloc` in C? @ stackoverflow](https://stackoverflow.com/a/17444554/1833118)

```
C11, 7.22.3.4 The malloc function

The malloc function allocates space for an object whose size is specified by size 
and whose value is indeterminate.
```

- [Specifically, what's dangerous about casting the result of malloc?](https://stackoverflow.com/q/1565496/1833118) 

- [Do I cast the result of malloc? @ stackoverflow](https://stackoverflow.com/q/605845/1833118)

```
int *sieve = malloc(sizeof *sieve * length);
```

- [How to find how much space is allocated by a call to malloc()?](https://stackoverflow.com/a/3891177/1833118)

It's not in the standard. 

But there are platform-specific functions to do this, like *\_msize* or *malloc\_usable\_size*.
