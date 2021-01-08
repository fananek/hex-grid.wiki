# AttributeDecodable

A type-erased `Decodable` value.

``` swift
public struct AttributeDecodable: Decodable
```

The `AttributeDecodable` type forwards decoding responsibilities
to an underlying value, hiding its specific underlying type.

You can decode mixed-type values in dictionaries
and other collections that require `Decodable` conformance
by declaring their contained type to be `AttributeDecodable`.

## Inheritance

`CustomDebugStringConvertible`, `CustomStringConvertible`, `Decodable`, `Equatable`

## Initializers

### `init(_:)`

``` swift
public init<T>(_ value: T?)
```

## Properties

### `value`

``` swift
let value: Any
```

### `description`

``` swift
var description: String
```

### `debugDescription`

``` swift
var debugDescription: String
```

## Methods

### `==(lhs:rhs:)`

``` swift
public static func ==(lhs: AttributeDecodable, rhs: AttributeDecodable) -> Bool
```
