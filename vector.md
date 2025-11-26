# Vector Type
```osl
type vector(T)
```
Dynamic array with automatic resizing (similar to C++ `std::vector`).

**Constructors:**

- `vector()` - Empty vector
- `vector(array)` - From array
- `vector(iterator)` - From iterator

**Operations:**

- `push(vector, value)` - Append element to vector
- `vector[index]` - Access element at index
- `set vector[index] = value` - Assign value to element at index
- `length(vector)` - Get length of vector
- `iter(vector)` - Create iterator over entire vector
- `iter(vector, from)` - Create iterator from start index
- `iter(vector, from, to)` - Create iterator over range
