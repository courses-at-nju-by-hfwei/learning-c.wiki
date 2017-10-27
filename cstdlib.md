## Function

### [`qsort`](http://www.cplusplus.com/reference/cstdlib/qsort/?kw=qsort)

`void qsort (void* base, size_t num, size_t size,
            int (*compar)(const void*,const void*));`

Sorts the `num` elements of the array pointed to by `base`, each element `size` bytes long, 
using the `compar` function to determine the order.

An example of `compar` function:

```
int compare (const void * a, const void * b) {
  return ( *(int*)a - *(int*)b );
}
```
