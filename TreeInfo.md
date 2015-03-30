# public class [TreeInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeInfo)
**Base Class**: [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo)  

## Fields
###### public [TreeInfoGen](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeInfoGen) m_generatedInfo

###### public [ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) m_class

###### public [Placement](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Placement) m_placementStyle

###### public [Availability](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Availability) m_availableIn

###### public float m_minScale

###### public float m_maxScale

###### public float m_minBrightness

###### public float m_maxBrightness

###### public bool m_createRuining

###### public [Variation[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeInfo.Variation) m_variations

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_mesh

###### public [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_material

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) m_defaultColor

###### public [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_renderMaterial

###### public float m_renderScale

###### public float m_renderOffset

###### public float m_renderClip

###### public [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_renderUv0

###### public [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_renderUv1

###### public [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_renderUv2

###### public [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_renderUv3

###### public [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_renderUv0B

###### public [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_renderUv1B

###### public [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_renderUv2B

###### public [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_renderUv3B

###### public float m_lodRenderDistance

###### public [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) m_lodMeshData1

###### public [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) m_lodMeshData4

###### public [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) m_lodMeshData8

###### public [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) m_lodMeshData16

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMesh1

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMesh4

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMesh8

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMesh16

###### public [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_lodMaterial

###### public [Vector4[]](http://docs.unity3d.com/ScriptReference/Vector4.html) m_lodLocations

###### public [Color[]](http://docs.unity3d.com/ScriptReference/Color.html) m_lodColors

###### public int m_lodCount

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_lodMin

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_lodMax

## Methods
###### public void InitializePrefab()

###### public void DestroyPrefab()

###### public void RefreshLevelOfDetail()

###### public void CheckReferences()

###### public [TreeInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeInfo) GetVariation(ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) r)

###### public void CalculateGeneratedInfo()

###### public void CalculateGeneratedInfo([MeshFilter[]](http://docs.unity3d.com/ScriptReference/MeshFilter.html) filters)

###### public void RenderMesh([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public string GetLocalizedTitle()

###### public string GetUncheckedLocalizedTitle()

###### public string GetLocalizedDescription()

###### public string GetLocalizedDescriptionShort()

###### public void TerrainUpdated([TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) heightArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) surfaceArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) zoneArea)

###### public void SetRenderParameters(int index, int tiles)

###### private void GenerateLodMesh()

###### public [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) GetService()

###### public [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) GetSubService()

###### public int GetConstructionCost()

###### public int GetMaintenanceCost()

