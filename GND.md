This document describes the format of Ragnarok Online .GND (**G**rou**ND**) files. GND files describe the ground geometry of maps, including texturing and lighting information.

All binary numeric values are in [little-endian](https://en.wikipedia.org/wiki/Endianness#Little-endian) byte-order.

## Structure
| Name | Type | Notes | Version
|-|-|-|-|
| Magic | `char[4]` | Always `"GRGN"`.
| Version | `char[2]` | Major, Minor (eg. `[1, 4]`)
| Width | `uint32` |
| Height | `uint32` |
| TileScale | `float32` |
| TextureCount | `uint32` |
| TextureNameLength | `uint32` |
| Textures | `char[TextureCount][TextureNameLength]`
| LightmapCount | `uint32` |
| LightmapSize | `int32[3]` | In `[Width, Height, Depth]` order, presumably
| Lightmaps | `Lightmap[LightmapCount]`
| FaceCount | `uint32`
| Faces | `Face[FaceCount]`
| Tiles | `Tile[Width*Height]`

## Face
| Name | Type | Notes | Version
|-|-|-|-|
| TextureCoordinates | `float[8]` |  In the following order: `[X0, X1, X2, X3, Y0, Y1, Y2, Y3]`
| TextureIndex | `uint16`
| LightmapIndex | `uint16`
| Lighting | `uint8[4]` | (RGBA color)

## Tile
| Name | Type | Notes | Version
|-|-|-|-|
| Heights | `float[4]`
| FaceIndices | `int32[3]` | Face indices for Z, Y and X axes, respectively. `-1` indicates no face.

## Lightmap
| Name | Type | Notes | Version
|-|-|-|-|
| Luminosity | `uint8[64]`
| Color | `uint8[192]`