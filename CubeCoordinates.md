# CubeCoordinates

Represents coordinates in Cube format using x, y and z axis

``` swift
public struct CubeCoordinates: Hashable, Codable
```

## Inheritance

`Codable`, `Equatable`, `Hashable`

## Initializers

### `init(x:y:z:)`

Basic Initializer

``` swift
public init(x: Int, y: Int, z: Int) throws
```

#### Parameters

  - x: Value of x axis.
  - y: Value of y axis.
  - z: Value of z axis.

#### Throws

`InvalidArgumentsError` in case sum of coordinates is not equal to zero.

### `init(x:y:z:)`

Initializer for Double type

``` swift
public init(x: Double, y: Double, z: Double)
```

> 

#### Parameters

  - x: Value of x axis.
  - y: Value of y axis.
  - z: Value of z axis.

## Properties

### `x`

``` swift
let x: Int
```

### `y`

``` swift
let y: Int
```

### `z`

``` swift
let z: Int
```

## Methods

### `toAxial()`

Converts coordinates to axial system

``` swift
public func toAxial() -> AxialCoordinates
```

### `toOffset(orientation:offsetLayout:)`

Converts coordinates to offset system

``` swift
public func toOffset(orientation: Orientation, offsetLayout: OffsetLayout) -> OffsetCoordinates
```

#### Parameters

  - orientation: See `OrientationEnumeration` options
  - offsetLayout: See `OffsetLayoutEnumeration` options

### `toPixel(orientation:hexSize:origin:)`

Converts coordinates to pixel coordinates

``` swift
public func toPixel(orientation: Orientation, hexSize: HexSize, origin: Point) -> Point
```

#### Parameters

  - orientation: See `OrientationEnumeration` options
  - hexSize: pixel size of a single hex in x and y axis
  - origin: pixel coordinates of a grid origin

### `==(lhs:rhs:)`

``` swift
public static func ==(lhs: CubeCoordinates, rhs: CubeCoordinates) -> Bool
```
