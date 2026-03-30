# Matrix and Vector

Read this page when the problem is dense numeric state kept directly in memory.

## Constructors

The constructors are:

```c
matrix *create_matrix(int rows, int cols);
vector *create_vector(int size);
```

`create_matrix` returns `NULL` for non-positive dimensions or allocation failure.

`create_vector` allocates a `double *data` buffer and installs the public method pointers.

## Public Struct Shape

The matrix API is a public-struct API. The caller sees and writes:

| Matrix field | Meaning |
| --- | --- |
| `data` | row-pointer array of `double *` rows |
| `rows` | current row count |
| `cols` | current column count |

The vector API is also a public-struct API:

| Vector field | Meaning |
| --- | --- |
| `data` | contiguous `double` buffer |
| `size` | current element count |

That means callers write values directly into `data` and then call the higher operations through method pointers.

## Matrix Operations

| Field | Meaning |
| --- | --- |
| `add` | returns a new matrix with elementwise sum |
| `subtract` | returns a new matrix with elementwise difference |
| `multiply` | returns a new matrix with matrix product |
| `determinant` | returns the determinant and writes error state |
| `transpose` | returns a new transposed matrix |
| `inverse` | returns a new inverse matrix or `NULL` |
| `resize` | resizes in place and returns `0` on success, `-1` on failure |
| `copy` | returns a new duplicate matrix |
| `print` | prints matrix contents |
| `destroy` | frees the matrix |

## Shape Rules

Addition and subtraction require equal shapes.

Multiplication requires `self->cols == other->rows`.

Determinant and inverse require a square matrix.

If a shape rule is violated, the operation returns `NULL` or reports an error according to the function shape.

## Resize Rules

`matrix->resize` preserves the overlapping rectangle between the old shape and the new shape.

If the matrix grows, new cells are zero-filled.

If resize fails, the shipped tests verify that the original matrix state remains intact.

`vector->resize` uses `realloc`. If the vector grows, new elements are zero-filled. On allocation failure it leaves the vector unchanged.

## Determinant and Inverse

`determinant` returns the numeric result and writes `*error = 0` on success or `*error = 1` on invalid input or working-memory failure.

`inverse` returns `NULL` for singular matrices or allocation failure.

## Ownership and Cleanup

Matrices own their row allocations and the row-pointer array.

Vectors own their `double *data` buffer.

Destroy them with `matrix->destroy(matrix)` and `vector->destroy(vector)`.

The new matrices returned by `add`, `subtract`, `multiply`, `transpose`, `inverse`, and `copy` belong to the caller.

## Example

```c
#include "matrix.h"

int main(void) {
    matrix *a = create_matrix(2, 2);
    matrix *b = create_matrix(2, 2);

    a->data[0][0] = 1; a->data[0][1] = 2;
    a->data[1][0] = 3; a->data[1][1] = 4;

    b->data[0][0] = 5; b->data[0][1] = 6;
    b->data[1][0] = 7; b->data[1][1] = 8;

    matrix *c = a->multiply(a, b);
    double value = c ? c->data[0][0] : -1.0;

    if (c) c->destroy(c);
    a->destroy(a);
    b->destroy(b);
    return value == 19.0 ? 0 : 1;
}
```

## Read Next

If the matrix and vector layer is only a base for a linear program, move to [[Linear-Programming-Solver|Linear Programming Solver]].
