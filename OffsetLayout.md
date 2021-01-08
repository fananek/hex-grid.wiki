# OffsetLayout

Enumeration for hexagonal grid offset layout

``` swift
public enum OffsetLayout
```

There are four offset types depending on orientation of hexagons.
The “row” types are used with with pointy top hexagons and the “column” types are used with flat top.

See `OrientationEnumeration`

  - Pointy on top orientation
    
      - odd-row (slide alternate rows right)
      - even-row (slide alternate rows left)

  - Flat on top orientation
    
      - odd-column (slide alternate columns up)
      - even-column (slide alternate columns down)

## Inheritance

`Codable`, `Int`

## Enumeration Cases

### `even`

``` swift
case even
```

### `odd`

``` swift
case odd
```
