# Range Type
```osl
type range(T) = { start T, end T }
```
Represents a range from start to end (inclusive of start, exclusive of end).

**Constructors:**

- `start : end` - Range literal using colon operator
- `range(start, end)` - Explicit constructor

**Operations:**

- `unpack(range)` - Unpack range into the start and end -values.
- `iter(range)` - Create iterator over range values
