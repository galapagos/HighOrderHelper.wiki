HighOrderHelper functions.

## Helper operators

Will use examples below to describe usage examples of operators.

```swift
let add = { (_ a: Int, _ b: Int) -> Int in
    return a + b
}

let double = { (_ a: Int) -> Int in
    return a * 2
}

let toString = { (_ input: Int) -> String in
    return "\(input)"
}
```

### Backward apply function operator

```swift
toString <| (add, 1) <| 2 // "3"
```

### Forward apply function operator

```swift
1 |> (add, 2) |> toString // "3"
```

### Composition function operators

```swift
let f1 = double >>> toString
f1(5) // "10"

let f2 = toString <<< double
f2(8) // "16"
```

## Helper functions

### identity

```swift
identity<T>(input: T) -> T
```

This function returns same to input value.

### always

```swift
always<T, U>(_ first: T, _ second: U) -> T
```

This function returns always first argument value.

### flip

```swift
flip<T, U, V>(_ f: (T, U) -> V) -> (U, T) -> V
```

This function returns a function that flip the argument of the given function.

### curry

```swift
curry<T, U, V>(_ f: (T, U) -> V) -> (T) -> (U) -> V
```

This function curry the given function and returns it.

This corresponds to a function with up to four arguments.

### uncurry

```swift
uncurry<T, U, V>(_ f: (T) -> (U) -> V) -> (T, U) -> V 
```

This function uncurry the given currys function and returns it.

This corresponds to a function with up to four arguments.
