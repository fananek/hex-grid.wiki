# CubeFractionalCoordinates

Represents coordinates in Cube format using x, y and z axis

``` swift
public struct CubeFractionalCoordinates: Hashable
```

## Inheritance

`Hashable`

## Initializers

### `init(x:y:z:)`

Basic Initializer

``` swift
public init(x: Double, y: Double, z: Double) throws
```

#### Parameters

  - x: Value of x axis.
  - y: Value of y axis.
  - z: Value of z axis.

#### Throws

`InvalidArgumentsError` in case sum of coordinates is not equal to zero.

## Properties

### `x`

``` swift
let x: Double
```

### `y`

``` swift
let y: Double
```

### `z`

``` swift
let z: Double
```
