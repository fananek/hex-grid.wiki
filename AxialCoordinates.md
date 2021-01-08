# AxialCoordinates

Represents coordinates in Axial format using q, r axis.
q - you can imagine as a column
r - you can imagine as a row

``` swift
public struct AxialCoordinates: Codable
```

Axial coordinates are used mainly for storage purposes.
Use it carefully because it can't be validated like Cube coordinates.

## Inheritance

`Codable`, `Equatable`

## Initializers

### `init(q:r:)`

Basic Initializer

``` swift
public init(q: Int, r: Int)
```

#### Parameters

  - q: Value of q axis (column).
  - r: Value of r axis (row).

## Properties

### `q`

``` swift
let q: Int
```

### `r`

``` swift
let r: Int
```

## Methods

### `toCube()`

Converts coordinates to cube system

``` swift
public func toCube() throws -> CubeCoordinates
```

#### Throws

`InvalidArgumentsError` in case sum of result coordinates is not equal to zero.

### `==(lhs:rhs:)`

``` swift
public static func ==(lhs: AxialCoordinates, rhs: AxialCoordinates) -> Bool
```
