# [TreeInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeInstance)
**Base Class**: System.ValueType  

## Fields
###### public uint m_nextGridTree

###### public short m_posX

###### public short m_posZ

###### public ushort m_posY

###### public ushort m_flags

###### public ushort m_infoIndex

## Properties
###### public [TreeInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeInfo) Info { get; set; }

###### public bool Single { get; set; }

###### public bool FixedHeight { get; set; }

###### public int GrowState { get; set; }

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) Position { get; set; }

## Methods
###### public void RenderInstance([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, uint treeID, int layerMask)

###### public static void RenderInstance([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [TreeInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeInfo) info, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float scale, float brightness)

###### public static void RenderLod([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [TreeInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeInfo) info)

###### public void CalculateTree(uint treeID)

###### public void UpdateTree(uint treeID)

###### public void TerrainUpdated(uint treeID, float minX, float minZ, float maxX, float maxZ)

###### public static void TerrainUpdated([TreeInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeInfo) info, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position)

###### public void AfterTerrainUpdated(uint treeID, float minX, float minZ, float maxX, float maxZ)

###### public bool OverlapQuad(uint treeID, [ColossalFramework.Math.Quad2](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Quad2) quad, float minY, float maxY)

###### public bool RayCast(uint treeID, [ColossalFramework.Math.Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) ray, out float t, out float targetSqr)

###### public bool CalculateGroupData(uint treeID, int layer, ref int vertexCount, ref int triangleCount, ref int objectCount, ref [RenderGroup.VertexArrays](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.VertexArrays) vertexArrays)

###### public static bool CalculateGroupData(ref int vertexCount, ref int triangleCount, ref int objectCount, ref [RenderGroup.VertexArrays](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.VertexArrays) vertexArrays)

###### public void PopulateGroupData(uint treeID, int layer, ref int vertexIndex, ref int triangleIndex, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) groupPosition, [RenderGroup.MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) data, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max, ref float maxRenderDistance, ref float maxInstanceDistance)

###### public static void PopulateGroupData([TreeInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeInfo) info, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float scale, float brightness, ref int vertexIndex, ref int triangleIndex, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) groupPosition, [RenderGroup.MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) data, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max, ref float maxRenderDistance, ref float maxInstanceDistance)

