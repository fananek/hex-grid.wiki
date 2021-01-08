# Cell

Represents single position in a grid

``` swift
public class Cell: Codable
```

## Inheritance

`Codable`, `Equatable`, `Hashable`

## Initializers

### `init(_:isBlocked:cost:attributes:)`

Basic Initializer

``` swift
public init(_ coordinates: CubeCoordinates, isBlocked: Bool = false, cost: Double = 0, attributes: [String: Attribute] = [String: Attribute]())
```

#### Parameters

  - coordinates: Cube coordinates of a cell
  - isBlocked: Bool value specipyfing whether cell is blocked or not
  - cost: Cost of passing the cell (used in pathfinding).

## Properties

### `coordinates`

``` swift
var coordinates: CubeCoordinates
```

### `isBlocked`

``` swift
var isBlocked: Bool
```

### `cost`

``` swift
var cost: Double
```

### `attributes`

``` swift
var attributes: [String: Attribute]
```

## Methods

### `rotate(_:)`

Rotate cell coordinates

``` swift
public func rotate(_ side: Rotation) throws
```

#### Parameters

  - side: Rotation enumeration (left or right)

#### Throws

`InvalidArgumentsError` in case underlying cube coordinates initializer propagate the error.

### `distance(to:)`

Manhattan distance to coordinates

``` swift
public func distance(to coordinates: CubeCoordinates) throws -> Int
```

#### Parameters

  - coordinates: Target coordinates

#### Throws

`InvalidArgumentsError` in case underlying cube coordinates initializer propagate the error.

#### Returns

Distance from current cell to target coordinates

### `distance(to:)`

Manhattan distance to cell

``` swift
public func distance(to cell: Cell) throws -> Int
```

#### Parameters

  - cell: Target cell

#### Throws

`InvalidArgumentsError` in case underlying cube coordinates initializer propagate the error.

#### Returns

Distance from current cell to target cell

### `hash(into:)`

``` swift
public func hash(into hasher: inout Hasher)
```

### `==(lhs:rhs:)`

``` swift
public static func ==(lhs: Cell, rhs: Cell) -> Bool
```
