# Types

  - [Cell](./Cell):
    Represents single position in a grid
  - [InvalidArgumentsError](./InvalidArgumentsError)
  - [Attribute](./Attribute):
    A type-erased `Codable` value.
  - [AttributeDecodable](./AttributeDecodable):
    A type-erased `Decodable` value.
  - [AttributeEncodable](./AttributeEncodable):
    A type-erased `Encodable` value.
  - [AxialCoordinates](./AxialCoordinates):
    Represents coordinates in Axial format using q, r axis.
    q - you can imagine as a column
    r - you can imagine as a row
  - [CubeCoordinates](./CubeCoordinates):
    Represents coordinates in Cube format using x, y and z axis
  - [CubeFractionalCoordinates](./CubeFractionalCoordinates):
    Represents coordinates in Cube format using x, y and z axis
  - [OffsetCoordinates](./OffsetCoordinates):
    Represents coordinates in Offset format using column and row.
  - [HexSize](./HexSize)
  - [Point](./Point)
  - [Direction](./Direction):
    Enumeration for direction
  - [Direction.Flat](./Direction_Flat)
  - [Direction.Pointy](./Direction_Pointy)
  - [GridShape](./GridShape):
    Enumeration for hexagonal grid shapes
  - [OffsetLayout](./OffsetLayout):
    Enumeration for hexagonal grid offset layout
  - [Orientation](./Orientation):
    Enumeration for hexagon orientation
  - [Rotation](./Rotation):
    Rotation Enumeration for hexagonal grid shapes
  - [HexGrid](./HexGrid):
    HexGrid is an entry point of the package. It represents a grid of hexagonal cells
