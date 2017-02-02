# Crate items

## Modules

Modules have no type

## Extern crate declaration

Extern crate declaration have no type

## Use declaration

Use declarations have no type

## Functions declaration / Generic functions declaration
```rust
fn foo(x1 : T1, x2: T2, ..., xn: Tn) -> T { value }
```

Functions declaration and Generic functions declaration does not have a type

**Constraints**
- `typeof(value) = T`

## Diverging function declaration
```rust
fn foo(x1 : T1, x2: T2, ..., xn: Tn) -> !
```

Diverging function declaration does not have a type

## Extern functions decalaration

```rust
extern fn "ABI" foo(x1 : T1, x2: T2, ..., xn: Tn) -> T { value }
```

This does not have a type
**Constraints**
- `typeof(value) = T`

## Type aliases

```rust
type A = B
```

**Constraints**
- `A = B`

## Struct declaration

Struct declarations have no types

```rust
struct S {
    f1: T1,
    f2: T2,
    ...
    fn: TN
}
```

**Constraint**
- S becomes a new type
- If S implement a trait T, there is an implicit conversion of S to T

## Enumeration declaration

```rust
enum E {
    V1,
    V2,
    ...
    Vn
}
```

**Constraints**
- E becomes a new type
- For all i from 1 to N
  - `typeof(Vi) = (x1 : T1, x2: T2, ..., xn: Tn) -> E`

## Constant items declaration
```rust
const x: T = value
```

Constant items declaration does not have type

**Constraints**
- `typeof(value) = T`

## Static items declaration

```rust
static x: T = value
```

Static items declaration does not have type

**Constraints**
- `typeof(value) = T`

## Trait declaration

```rust
trait T {

}
```

Trait declaration does not have type

**Constraints**
- T become a new type
- If T implement S then T there is an implicit conversion of T to S

## Implementation

Implementation does not have a type

### Struct implementation

```rust
struct S {}

impl S {
    fn foo(self: T1, x2: T2, ...) -> R {}
}
```

**Constraint**
- if a function contains a `self` argument, then `typeof(self) = S`

### Trait implementation

```rust
struct S {}

trait T {}

impl T for S {
    fn foo(self: T1, x2: T2, ...) -> R {}
}
```

**Constraint**
- if a function contains a `self` argument, then `typeof(self) = S`

## External blocks

External blocks does not have a type


