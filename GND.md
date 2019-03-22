This document describes the format of Ragnarok Online .GND (ground) files.

All binary numeric values are in [little-endian](https://en.wikipedia.org/wiki/Endianness#Little-endian) byte-order.

# GND Contents
The GND (**G**rou**ND**) files describe the ground geometry of maps, including texturing and lighting information.

## Structure
| Name | Type | Notes |
|-|-|-|
| Magic | `char[4]` | Always `GRGN`.
| Unknown1 | `char[2]` | Always(?) [7, 1]
| Width | `uint32` |
| Height | `uint32` |
| Unknown2 | `uint32` |
| TextureCount | `uint32` |
| Unknown3 | `uint32` |
| Textures | `Texture[TextureCount]`
| UnknownsCount | `uint32` |
| Scale | `int32[3]` | In `[X, Y, Z]` order, presumably
| Unknowns | `Unknown[UnknownsCount]`
| FaceCount | `uint32`
| Faces | `Face[FaceCount]`
| Tiles | `Tile[Width*Height]`

## Texture
| Name | Type | Notes |
|-|-|-|
| Path | `char[32]` | Null-terminated string with [EUC-KR](https://en.wikipedia.org/wiki/Extended_Unix_Code#EUC-KR) encoding. Bytes past the null-terminator are garbage.
| Unknown1 | `uint8[48]`

## Face
| Name | Type | Notes |
|-|-|-|
| TextureCoordinates | `float[8]` |  In the following order: `[X0, X1, X2, X3, Y0, Y1, Y2, Y3]`
| TextureIndex | `uint16`
| UnknownsIndex | `uint16`
| Lighting | `uint8[4]

## Tile
| Name | Type | Notes |
|-|-|-|
| Heights | `float[4]`
| FaceIndices | `int32[3]` | Appear to be indices into the `Face` list, though values are `<= FaceCount / 2`. Unknown purpose.

## Unknown
| Name | Type | Notes |
|-|-|-|
| Unknown1 | `uint8[256]`