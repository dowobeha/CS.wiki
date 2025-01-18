An enumerated data type (enumeration) is a type with a fixed, finite, ordered set of possible values.

In some languages, each enumeration has an **underlying type**. In such languages, each enumerated value has a corresponding value of the underlying type.
# Examples 
### C++

C++ supports user-defined [scoped enumerations](https://en.cppreference.com/w/cpp/language/enum). Unless otherwise specified, the underlying enumerated values default to unsigned integer values beginning with `0`.

```c++
enum class DayOfWeek {
	Sunday, Monday, Tuesday, Wednesday, Thursday, Friday, Saturday
};

DayOfWeek today = DayOfWeek::Saturday; // value is of type DayOfWeek
int value = today;                     // value is the integer 6
```

In this example, the underlying value of `DayOfWeek::Sunday` is the unsigned integer `0`, while `DayOfWeek::Monday` has underlying integer value `1`, and `DayOfWeek::Saturday` has underlying integer value 6.

### Swift

Swift supports user-defined [scoped enumerations](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/enumerations/). In Swift, enumerated values do not have an underlying type unless one is explicitly specified. 

```swift
enum DayOfWeek {
	case Sunday
	case Monday
	case Tuesday
	case Wednesday
	case Thursday
	case Friday
	case Saturday
}
```

This could equivalently be written as

```swift
enum DayOfWeek {
	case Sunday, Monday, Tuesday, Wednesday, Thursday, Friday, Saturday
}
```


In the examples shown above, `DayOfWeek` has no underlying type.

```swift
enum DayOfWeek : Int {
	case Sunday = 0, Monday, Tuesday, Wednesday, Thursday, Friday, Saturday
}

let today : DayOfWeek = DayOfWeek.Saturday // value is of type DayOfWeek
let value : Int = today.rawValue           // value is the integer 6
```

In this example, the underlying raw value of `DayOfWeek.Sunday` is the unsigned integer `0`, while `DayOfWeek.Monday` has raw value `1`, and `DayOfWeek.Saturday` has raw value 6.
### Rust

Rust has a boolean data type called [bool](https://doc.rust-lang.org/std/primitive.bool.html#:~:text=Primitive%20Type%20bool&text=The%20boolean%20type.,be%20either%20true%20or%20false%20.), with literal values `true` and `false`.

```rust
let skyIsBlue = true;
```


### Python

Python has a boolean data type called [bool](https://docs.python.org/3/library/stdtypes.html#boolean-type-bool), with literal values `True` and `False`.

```python
skyIsBlue = True
```
