# OffsetCoordinates

Represents coordinates in Offset format using column and row.

``` swift
public struct OffsetCoordinates
```

Offset coordinates, usually used for rendering and UI purposes.

## Inheritance

`Equatable`

## Initializers

### `init(column:row:orientation:offsetLayout:)`

Basic Initializer

``` swift
public init(column: Int, row: Int, orientation: Orientation, offsetLayout: OffsetLayout)
```

#### Parameters

  - column: Value of horizontal axis.
  - row: Value of vertical axis.
  - orientation: See `OrientationEnumeration` options
  - offsetLayout: See `OffsetLayoutEnumeration` options

## Properties

### `row`

``` swift
let row: Int
```

### `column`

``` swift
let column
```

### `orientation`

``` swift
let orientation: Orientation
```

### `offsetLayout`

``` swift
let offsetLayout: OffsetLayout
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
public static func ==(lhs: OffsetCoordinates, rhs: OffsetCoordinates) -> Bool
```
