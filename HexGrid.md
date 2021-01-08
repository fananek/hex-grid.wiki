# HexGrid

HexGrid is an entry point of the package. It represents a grid of hexagonal cells

``` swift
public class HexGrid: Codable
```

## Inheritance

`Codable`

## Initializers

### `init(cells:orientation:offsetLayout:hexSize:origin:attributes:)`

Default initializer

``` swift
public init(cells: Set<Cell>, orientation: Orientation = Orientation.pointyOnTop, offsetLayout: OffsetLayout = OffsetLayout.even, hexSize: HexSize = HexSize(width: 10.0, height: 10.0), origin: Point = Point(x: 0, y: 0), attributes: [String: Attribute] = [String: Attribute]())
```

#### Parameters

  - cells: grid cells `Set<Cell>`
  - orientation: Grid `Orientation` enumeration
  - offsetLayout: `OffsetLayout` enumeration (used to specify row or column offset for rectangular grids)
  - hexSize: `HexSize`
  - origin: Grid origin coordinates (used for drawing related math)

### `init(shape:orientation:offsetLayout:hexSize:origin:attributes:)`

Initializer with generated grid shape

``` swift
public init(shape: GridShape, orientation: Orientation = Orientation.pointyOnTop, offsetLayout: OffsetLayout = OffsetLayout.even, hexSize: HexSize = HexSize(width: 10.0, height: 10.0), origin: Point = Point(x: 0, y: 0), attributes: [String: Attribute] = [String: Attribute]())
```

#### Parameters

  - shape: Shape to be generated
  - orientation: Grid `Orientation` enumeration
  - offsetLayout: `OffsetLayout` enumeration (used to specify row or column offset for rectangular grids)
  - hexSize: `HexSize`
  - origin: Grid origin coordinates (used for drawing related math)

## Properties

### `orientation`

``` swift
var orientation: Orientation
```

### `offsetLayout`

``` swift
var offsetLayout: OffsetLayout
```

### `hexSize`

``` swift
var hexSize: HexSize
```

### `origin`

``` swift
var origin: Point
```

### `cells`

``` swift
var cells: Set<Cell>
```

### `attributes`

``` swift
var attributes: [String: Attribute]
```

### `pixelWidth`

``` swift
var pixelWidth: Double = 0
```

### `pixelHeight`

``` swift
var pixelHeight: Double = 0
```

## Methods

### `allCellsCoordinates()`

Coordinates of all available grid cells

``` swift
public func allCellsCoordinates() -> Set<CubeCoordinates>
```

#### Returns

`Set<CubeCoordinates>`

### `nonBlockedCells()`

All non-blocked grid cells

``` swift
public func nonBlockedCells() -> Set<Cell>
```

#### Returns

`Set<Cell>`

### `nonBlockedCellsCoordinates()`

All non-blocked grid cells coordinates

``` swift
public func nonBlockedCellsCoordinates() -> Set<CubeCoordinates>
```

#### Returns

`Set<CubeCoordinates>`

### `blockedCells()`

All blocked grid cells

``` swift
public func blockedCells() -> Set<Cell>
```

#### Returns

`Set<Cell>`

### `blockedCellsCoordinates()`

All blocked grid cells coordinates

``` swift
public func blockedCellsCoordinates() -> Set<CubeCoordinates>
```

#### Returns

`Set<CubeCoordinates>`

### `cellAt(_:)`

Tries to get a grid cells for specified coordinates

``` swift
public func cellAt(_ coordinates: CubeCoordinates) -> Cell?
```

#### Parameters

  - coordinates: `CubeCoordinates`

#### Returns

`Cell` or `nil` in case cell with provided coordinates doesn't exist

### `isValidCoordinates(_:)`

Check whether grid cells with specified coordinates exists

``` swift
public func isValidCoordinates(_ coordinates: CubeCoordinates) -> Bool
```

#### Parameters

  - coordinates: `CubeCoordinates`

#### Returns

`Bool`

### `neighbor(for:at:)`

Search for a cell neighbor at specified direction

``` swift
public func neighbor(for cell: Cell, at direction: Int) throws -> Cell?
```

> 

#### Parameters

  - cell: `cell`
  - direction: `Int` index of direction

#### Throws

`InvalidArgumentsError` in case underlying cube coordinates initializer propagate the error.

#### Returns

`Cell` or `nil` in case neighbor cell doesn't exist on the grid

### `neighborCoordinates(for:at:)`

Search for a neighbor coordinates at specified direction

``` swift
public func neighborCoordinates(for coordinates: CubeCoordinates, at direction: Int) throws -> CubeCoordinates?
```

> 

#### Parameters

  - coordinates: `CubeCoordinates`
  - direction: `Int` index of direction

#### Throws

`InvalidArgumentsError` in case underlying cube coordinates initializer propagate the error.

#### Returns

`CubeCoordinates` or `nil` in case neighbor coordinates are not valid

### `neighbors(for:)`

Get all available neighbor cells for specified cell

``` swift
public func neighbors(for cell: Cell) throws -> Set<Cell>
```

#### Parameters

  - cell: `Cell`

#### Throws

`InvalidArgumentsError` in case underlying cube coordinates initializer propagate the error.

#### Returns

`Set<Cell>`

### `neighborsCoordinates(for:)`

Get all available neighbor coordinates for specified coordinates

``` swift
public func neighborsCoordinates(for coordinates: CubeCoordinates) throws -> Set<CubeCoordinates>
```

#### Parameters

  - coordinates: `CubeCoordinates`

#### Throws

`InvalidArgumentsError` in case underlying cube coordinates initializer propagate the error.

#### Returns

`Set<CubeCoordinates>`

### `diagonalNeighbor(for:at:)`

Search for a cell neighbor at specified diagonal direction

``` swift
public func diagonalNeighbor(for cell: Cell, at direction: Int) throws -> Cell?
```

> 

#### Parameters

  - cell: `cell`
  - direction: `Int` index of direction

#### Throws

`InvalidArgumentsError` in case underlying cube coordinates initializer propagate the error.

#### Returns

`Cell` or `nil` in case neighbor cell doesn't exist on the grid

### `diagonalNeighborCoordinates(for:at:)`

Search for a neighbor coordinates at specified diagonal direction

``` swift
public func diagonalNeighborCoordinates(for coordinates: CubeCoordinates, at direction: Int) throws -> CubeCoordinates?
```

> 

#### Parameters

  - coordinates: `CubeCoordinates`
  - direction: `Int` index of direction

#### Throws

`InvalidArgumentsError` in case underlying cube coordinates initializer propagate the error.

#### Returns

`CubeCoordinates` or `nil` in case neighbor coordinates are not valid

### `diagonalNeighbors(for:)`

Get all available diagonal neighbor cells for specified cell

``` swift
public func diagonalNeighbors(for cell: Cell) throws -> Set<Cell>
```

#### Parameters

  - cell: `Cell`

#### Throws

`InvalidArgumentsError` in case underlying cube coordinates initializer propagate the error.

#### Returns

`Set<Cell>`

### `diagonalNeighborsCoordinates(for:)`

Get all available diagonal neighbor coordinates for specified coordinates

``` swift
public func diagonalNeighborsCoordinates(for coordinates: CubeCoordinates) throws -> Set<CubeCoordinates>
```

#### Parameters

  - coordinates: `CubeCoordinates`

#### Throws

`InvalidArgumentsError` in case underlying cube coordinates initializer propagate the error.

#### Returns

`Set<CubeCoordinates>`

### `lineCoordinates(from:to:)`

Search for coordinates making a line from origin to target coordinates

``` swift
public func lineCoordinates(from origin: CubeCoordinates, to target: CubeCoordinates) throws -> Set<CubeCoordinates>?
```

#### Parameters

  - origin: `CubeCoordinates`
  - target: `CubeCoordinates`

#### Throws

`InvalidArgumentsError` in case underlying cube coordinates initializer propagate the error.

#### Returns

`Set<CubeCoordinates>` or `nil` in case valid line doesn't exist

### `line(from:to:)`

Search for cells making a line from origin to target cell

``` swift
public func line(from origin: Cell, to target: Cell) throws -> Set<Cell>?
```

#### Parameters

  - origin: `Cell`
  - target: `Cell`

#### Throws

`InvalidArgumentsError` in case underlying cube coordinates initializer propagate the error.

#### Returns

`Set<Cell>` or `nil` in case valid line doesn't exist

### `ringCoordinates(from:in:includingBlocked:)`

Search for coordinates making a ring from origin coordinates in specified radius

``` swift
public func ringCoordinates(from coordinates: CubeCoordinates, in radius: Int, includingBlocked: Bool = false) throws -> Set<CubeCoordinates>
```

> 

#### Parameters

  - coordinates: `CubeCoordinates`
  - radius: `Int`
  - includingBlocked: optional `Bool`

#### Throws

`InvalidArgumentsError` in case underlying cube coordinates initializer propagate the error.

#### Returns

`Set<CubeCoordinates>`

### `ring(from:in:includingBlocked:)`

Search for cells making a ring from origin cell in specified radius

``` swift
public func ring(from cell: Cell, in radius: Int, includingBlocked: Bool = false) throws -> Set<Cell>
```

> 

#### Parameters

  - cell: `Cell`
  - radius: `Int`
  - includingBlocked: optional `Bool`

#### Throws

`InvalidArgumentsError` in case underlying cube coordinates initializer propagate the error.

#### Returns

`Set<Cell>`

### `filledRingCoordinates(from:in:includingBlocked:)`

Search for coordinates making a filled ring from origin coordinates in specified radius

``` swift
public func filledRingCoordinates(from coordinates: CubeCoordinates, in radius: Int, includingBlocked: Bool = false) throws -> Set<CubeCoordinates>
```

> 

#### Parameters

  - coordinates: `CubeCoordinates`
  - radius: `Int`
  - includingBlocked: optional `Bool`

#### Throws

`InvalidArgumentsError` in case underlying cube coordinates initializer propagate the error.

#### Returns

`Set<CubeCoordinates>`

### `filledRing(from:in:includingBlocked:)`

Search for cells making a filled ring from origin cell in specified radius

``` swift
public func filledRing(from cell: Cell, in radius: Int, includingBlocked: Bool = false) throws -> Set<Cell>
```

> 

#### Parameters

  - cell: `Cell`
  - radius: `Int`
  - includingBlocked: optional `Bool`

#### Throws

`InvalidArgumentsError` in case underlying cube coordinates initializer propagate the error.

#### Returns

`Set<Cell>`

### `findReachableCoordinates(from:in:)`

Search for all coordinates reachable from origin coordinates within specified number of steps

``` swift
public func findReachableCoordinates(from coordinates: CubeCoordinates, in steps: Int) throws -> Set<CubeCoordinates>
```

> 

#### Parameters

  - coordinates: `CubeCoordinates` origin
  - steps: maximum number of steps

#### Throws

`InvalidArgumentsError` in case underlying cube coordinates initializer propagate the error.

#### Returns

`Set<CubeCoordinates>`

### `findReachable(from:in:)`

Search for all cells reachable from origin cell within specified number of steps

``` swift
public func findReachable(from cell: Cell, in steps: Int) throws -> Set<Cell>
```

> 

#### Parameters

  - cell: `Cell` origin
  - steps: maximum number of steps

#### Throws

`InvalidArgumentsError` in case underlying cube coordinates initializer propagate the error.

#### Returns

`Set<Cell>`

### `findPathCoordinates(from:to:)`

Search for the shortest path from origin to target coordinates

``` swift
public func findPathCoordinates(from origin: CubeCoordinates, to target: CubeCoordinates) throws -> [CubeCoordinates]?
```

> 

#### Parameters

  - origin: `CubeCoordinates` starting position
  - target: `CubeCoordinates` target position

#### Throws

`InvalidArgumentsError` in case underlying cube coordinates initializer propagate the error.

#### Returns

`[CubeCoordinates]` sorted array of adjacent coordinates or `nil` in case valid path doesn't exist

### `findPath(from:to:)`

Search for the shortest path from origin to target cell

``` swift
public func findPath(from origin: Cell, to target: Cell) throws -> [Cell]?
```

> 

#### Parameters

  - origin: `Cell` starting position
  - target: `Cell` target position

#### Throws

`InvalidArgumentsError` in case underlying cube coordinates initializer propagate the error.

#### Returns

`[Cell]` sorted array of adjacent cells or `nil` in case valid path doesn't exist

### `polygonCorners(for:)`

Calculate screen coordinates for corners all hexagon

``` swift
public func polygonCorners(for cell: Cell) -> [Point]
```

> 

#### Parameters

  - cell: `Cell`

#### Returns

`[Point]` Array of points (x, y - screen coordinates). Each point represents one of polygon (hexagon) corners.

### `pixelCoordinates(for:)`

Calculate screen coordinates for center of a hexagon

``` swift
public func pixelCoordinates(for cell: Cell) -> Point
```

> 

#### Parameters

  - cell: `Cell`

#### Returns

`Point` (x, y - screen coordinates) of a cell center

### `cellAt(_:)`

Get cell for specified screen coordinates

``` swift
public func cellAt(_ pixelCoordinates: Point) throws -> Cell?
```

> 

#### Parameters

  - pixelCoordinates: `Point` (x, y - screen coordinates)

#### Returns

`Cell?` or `nil` if cell doesn't exist for provided screen coordinates
