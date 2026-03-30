# Deque

Read this page when you need both ends of the sequence to be first-class operations and you still want indexed reads.

## Constructor and API

The deque constructor is:

```c
deque *create_deque(int capacity);
```

The public API is free-function based:

| Function | Meaning |
| --- | --- |
| `deque_push_front` | inserts one element at the front |
| `deque_push_back` | inserts one element at the back |
| `deque_pop_front` | removes and returns the front element or `NULL` |
| `deque_pop_back` | removes and returns the back element or `NULL` |
| `deque_peek_front` | returns the front element or `NULL` |
| `deque_peek_back` | returns the back element or `NULL` |
| `deque_get` | returns the element at a logical index or `NULL` |
| `deque_size` | returns the current count |
| `deque_is_empty` | returns whether the deque is empty |
| `deque_free` | frees deque storage |

## Storage Model

The deque is a circular buffer with dynamic growth.

If `capacity <= 0`, construction falls back to `16`.

When the buffer fills, capacity doubles and the stored pointers are rewritten into logical order.

That gives 3 properties that matter to callers:

Front and back operations are direct.

Indexed reads through `deque_get` are direct by logical position, not by physical slot.

Wrap-around is an internal detail. The logical order seen by `deque_get`, `peek`, and `pop` stays consistent after wrap-around and after resize.

## Boundary Behavior

`deque_pop_front`, `deque_pop_back`, `deque_peek_front`, and `deque_peek_back` return `NULL` when the deque is empty.

`deque_get` returns `NULL` for negative indices, indices greater than or equal to the current size, or a `NULL` deque.

`deque_size(NULL)` returns `0`.

`deque_is_empty(NULL)` returns `true`.

The shipped tests also exercise `NULL` safety for the mutating API. `deque_push_front(NULL, ...)`, `deque_push_back(NULL, ...)`, and `deque_free(NULL)` do not crash.

## Ownership and Cleanup

The deque stores pointers and never frees the pointed-to payloads.

Destroy the deque with `deque_free`. Free user payloads in your own code when your program owns them.

## When to Prefer a Deque

Use a deque instead of a queue when you need both front and back operations.

Use a deque instead of a list when the main operations are at the ends and you still want indexed reads.

Use a queue or stack instead of a deque when one removal policy is enough and you do not need random access.
