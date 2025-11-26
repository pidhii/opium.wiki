# Optional Type
```osl
type T?
```
Nullable/optional type using the `?` type constructor. Represents values that can be null.

**Constructors:**

- (macro) `null` - The null value

**Operations:**

- `*optional` - Dereference to extract value or raise error
- `bool(optional)` - Convert to boolean to check if non-null
- Pattern matching with `Some(T)` or `Nothing()` constructors
