This document describes the format of Ragnarok Online .RSM (**M**odel) files. RSM files describe individual models, and include basic animation information.

The model consists of a hierarchical structure of a one or more meshes.

All binary numeric values are in [little-endian](https://en.wikipedia.org/wiki/Endianness#Little-endian) byte-order.

## Structure
| Name | Type | Notes | Version
|-|-|-|-|
| Magic | `char[4]` | Always `"GRSM"`.
| Version | `char[2]` | Major, Minor (eg. `[1, 4]`)
| AnimationLength | `uint32`
| ShadeType | `uint32`
| Alpha | `uint8` | | `>= 1.4`
| Unknown | `uint8[16]`
| TextureCount | `uint32`
| Textures | `char[TextureCount][40]`
| RootNodeName | `char[40]`
| NodeCount | `uint32`
| Nodes | `Node[NodeCount]`

## Types
### Node
| Name | Type | Notes | Version
|-|-|-|-|
| Name | `char[40]`
| ParentName | `char[40]` | The `Name` of the parent `Node`. Child nodes inherit parent transforms.
| TextureCount | `uint32`
| TextureIndices | `uint32[TextureCount]`
| Transform | `float[12]` | See below.
| Location | `Vector`
| RotationAngle | `float32`
| RotationAxis | `Vector`
| Scale | `Vector`
| VertexCount | `uint32`
| Vertices | `Vertex[VertexCount]`
| TexCoordCount | `uint32`
| TexCoords | `TexCoord[TexCoordCount]`
| FaceCount | `uint32`
| Faces | `Face[FaceCount]`

The `Transform` property is a 3x4 [column-major transform matrix](https://en.wikipedia.org/wiki/Row-_and_column-major_order). (ie. the translation component of the matrix is stored in the last 3 components). All vertices should have their positions transformed by this matrix prior to positioning using the `Location`, `Rotation` and `Scale` components.

### Face
| Name | Type
|-|-|
| VertexIndices | `uint16[3]`
| TexCoordIndices | `uint16[3]`
| TextureIndex | `uint16`
| Padding | `uint16`
| IsTwoSided | `uint32`
| SmoothingGroup | `uint32` | Faces with a shared smoothing group are treated

### TexCoord
| Name | Type
|-|-|
| Unknown | `uint32`
| U | `float`
| V | `float`

### Vector
| Name | Type
|-|-|
| X | `float`
| Y | `float`
| Z | `float`