# public struct [PropInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInstance)
**Base Class**: ValueType  

## Fields
###### public ushort m_nextGridProp

###### public short m_posX

###### public short m_posZ

###### public ushort m_posY

###### public ushort m_angle

###### public ushort m_flags

###### public ushort m_infoIndex

## Properties
###### public [PropInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo) Info { get; set; }

###### public bool Single { get; set; }

###### public bool FixedHeight { get; set; }

###### public bool Blocked { get; set; }

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) Position { get; set; }

###### public float Angle { get; set; }

## Methods
###### public void RenderInstance([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ushort propID, int layerMask)

###### public static void RenderInstance([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [PropInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo) info, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float scale, float angle, [Color](http://docs.unity3d.com/ScriptReference/Color.html) color, [Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) objectIndex, bool active)

###### public static void RenderInstance([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [PropInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo) info, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float scale, float angle, [Color](http://docs.unity3d.com/ScriptReference/Color.html) color, [Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) objectIndex, bool active, [Texture](http://docs.unity3d.com/ScriptReference/Texture.html) heightMap, [Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) heightMapping, [Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) surfaceMapping)

###### public static void RenderLod([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [PropInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo) info)

###### public void CalculateProp(ushort propID)

###### public void UpdateProp(ushort propID)

###### public void TerrainUpdated(ushort propID, float minX, float minZ, float maxX, float maxZ)

###### public static void TerrainUpdated([PropInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo) info, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position)

###### public void AfterTerrainUpdated(ushort propID, float minX, float minZ, float maxX, float maxZ)

###### public bool OverlapQuad(ushort propID, [Quad2](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Quad2) quad, float minY, float maxY)

###### public bool RayCast(ushort propID, [Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) ray, out float t, out float targetSqr)

###### public bool CalculateGroupData(ushort propID, int layer, ref int vertexCount, ref int triangleCount, ref int objectCount, ref [VertexArrays](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.VertexArrays) vertexArrays)

###### public static bool CalculateGroupData(ref int vertexCount, ref int triangleCount, ref int objectCount, ref [VertexArrays](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.VertexArrays) vertexArrays)

###### public void PopulateGroupData(ushort propID, int layer, ref int vertexIndex, ref int triangleIndex, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) groupPosition, [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) data, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max, ref float maxRenderDistance, ref float maxInstanceDistance)

###### public static void PopulateGroupData([PropInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo) info, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float scale, float angle, [Color](http://docs.unity3d.com/ScriptReference/Color.html) color, ref int vertexIndex, ref int triangleIndex, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) groupPosition, [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) data, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max, ref float maxRenderDistance, ref float maxInstanceDistance)

