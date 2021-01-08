# Attribute

A type-erased `Codable` value.

``` swift
public struct Attribute: Codable
```

The `Attribute` type forwards encoding and decoding responsibilities
to an underlying value, hiding its specific underlying type.

You can encode or decode mixed-type values in dictionaries
and other collections that require `Encodable` or `Decodable` conformance
by declaring their contained type to be `Attribute`.

> 

> 

## Inheritance

`Codable`, `CustomDebugStringConvertible`, `CustomStringConvertible`, `Equatable`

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
public static func ==(lhs: Attribute, rhs: Attribute) -> Bool
```
