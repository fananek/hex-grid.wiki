# AttributeEncodable

A type-erased `Encodable` value.

``` swift
public struct AttributeEncodable: Encodable
```

The `AttributeEncodable` type forwards encoding responsibilities
to an underlying value, hiding its specific underlying type.

You can encode mixed-type values in dictionaries
and other collections that require `Encodable` conformance
by declaring their contained type to be `AttributeEncodable`.

## Inheritance

`CustomDebugStringConvertible`, `CustomStringConvertible`, `Encodable`, `Equatable`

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
public static func ==(lhs: AttributeEncodable, rhs: AttributeEncodable) -> Bool
```
