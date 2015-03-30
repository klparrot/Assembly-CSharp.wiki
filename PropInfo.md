# public class [PropInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo)
**Base Class**: [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo)  

## Fields
###### public [PropInfoGen](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfoGen) m_generatedInfo

###### public [ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) m_class

###### public [Placement](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Placement) m_placementStyle

###### public [Availability](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Availability) m_availableIn

###### public float m_minScale

###### public float m_maxScale

###### public bool m_useColorVariations

###### public bool m_createRuining

###### public bool m_alwaysActive

###### public bool m_lodHasDifferentShader

###### public [GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) m_lodObject

###### public [DoorType](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo.DoorType) m_doorType

###### public [Variation[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo.Variation) m_variations

###### public [ParkingSpace[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo.ParkingSpace) m_parkingSpaces

###### public [SpecialPlace[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo.SpecialPlace) m_specialPlaces

###### public [Effect[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo.Effect) m_effects

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_mesh

###### public [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_material

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMesh

###### public [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_lodMaterial

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) m_color0

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) m_color1

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) m_color2

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) m_color3

###### public bool m_isDecal

###### public bool m_isMarker

###### public bool m_requireHeightMap

###### public float m_maxRenderDistance

###### public float m_lodRenderDistance

###### public bool m_hasRenderer

###### public bool m_hasEffects

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMeshCombined1

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMeshCombined4

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMeshCombined8

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMeshCombined16

###### public [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_lodMaterialCombined

###### public [Vector4[]](http://docs.unity3d.com/ScriptReference/Vector4.html) m_lodLocations

###### public [Vector4[]](http://docs.unity3d.com/ScriptReference/Vector4.html) m_lodObjectIndices

###### public [Color[]](http://docs.unity3d.com/ScriptReference/Color.html) m_lodColors

###### public int m_lodCount

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_lodMin

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_lodMax

###### public [Texture](http://docs.unity3d.com/ScriptReference/Texture.html) m_lodHeightMap

###### public [Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) m_lodHeightMapping

###### public [Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) m_lodSurfaceMapping

###### public const int VariationCount = 8

## Methods
###### public void InitializePrefab()

###### public void DestroyPrefab()

###### public void RefreshLevelOfDetail()

###### public void CheckReferences()

###### public [PropInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo) GetVariation(ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) r)

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) r)

###### public void CalculateGeneratedInfo()

###### public void CalculateGeneratedInfo([MeshFilter[]](http://docs.unity3d.com/ScriptReference/MeshFilter.html) filters)

###### private void InitMeshDataDecal()

###### public void InitMeshData([Rect](http://docs.unity3d.com/ScriptReference/Rect.html) atlasRect, [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) rgbAtlas, [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) xysAtlas, [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) aciAtlas)

###### public void RenderMesh([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public string GetLocalizedTitle()

###### public string GetUncheckedLocalizedTitle()

###### public string GetLocalizedDescription()

###### public string GetLocalizedDescriptionShort()

###### public void TerrainUpdated([TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) heightArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) surfaceArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) zoneArea)

###### public int GetConstructionCost()

###### public int GetMaintenanceCost()

