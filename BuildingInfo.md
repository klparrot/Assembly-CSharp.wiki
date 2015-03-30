# [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo)
**Base Class**: [BuildingInfoBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfoBase)  

## Fields
###### public [ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) m_class

###### public [MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) m_UnlockMilestone

###### public [ItemClass.Placement](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Placement) m_placementStyle

###### public [ItemClass.Availability](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Availability) m_availableIn

###### public bool m_AssetEditorTemplate

###### public [BuildingInfo.PlacementMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo.PlacementMode) m_placementMode

###### public int m_cellWidth

###### public int m_cellLength

###### public bool m_circular

###### public bool m_fullPavement

###### public bool m_fullGravel

###### public bool m_clipTerrain

###### public bool m_expandFrontYard

###### public bool m_useColorVariations

###### public bool m_flattenTerrain

###### public bool m_autoRemove

###### public [UnityEngine.Vector2[]](http://docs.unity3d.com/ScriptReference/Vector2.html) m_pavementAreas

###### public TerrainModify.Surface[] m_cellSurfaces

###### public BuildingInfo.Prop[] m_props

###### public BuildingInfo.MeshInfo[] m_subMeshes

###### public BuildingInfo.PathInfo[] m_paths

###### public [AudioInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioInfo) m_customLoopSound

###### public [BuildingAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingAI) m_buildingAI

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) m_color0

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) m_color1

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) m_color2

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) m_color3

###### public [BuildingTypeGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingTypeGuide) m_notUsedGuide

###### public float m_renderSize

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_centerOffset

###### public bool m_lodMissing

###### public bool m_hasParkingSpaces

###### public int m_treeLayers

###### public BuildingInfo.Prop[] m_enterDoors

###### public BuildingInfo.Prop[] m_exitDoors

###### public BuildingInfo.Prop[] m_specialPlaces

###### public float m_maxPropDistance

###### public float m_maxHeightOffset

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_size

###### public bool m_hasPedestrianPaths

###### public [ColossalFramework.SavedBool](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedBool) m_unlocked

###### public bool m_alreadyUnlocked

###### private [UnityEngine.Animator](http://docs.unity3d.com/ScriptReference/Animator.html) m_animator

###### private [UnityEngine.Renderer[]](http://docs.unity3d.com/ScriptReference/Renderer.html) m_renderers

###### public static bool m_renderFloors

###### private static [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_propDecalSceneMaterial

###### public const int WidthCount = 4

###### public const int LengthCount = 4

###### public const int VariationCount = 8

## Methods
###### public void InitializePrefab()

###### public void TempInitializePrefab()

###### public void DestroyPrefab()

###### public void RefreshLevelOfDetail()

###### public void InitializePrefabInstance()

###### public void DestroyPrefabInstance()

###### public void SetRenderParameters([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [UnityEngine.Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) rotation, [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) buildingState, [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) objectIndex, float active, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color)

###### public void SetRenderParameters([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [UnityEngine.Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) rotation, [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) buildingState, [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) objectIndex, int state, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color)

###### public void CheckReferences()

###### public void CalculateGeneratedInfo()

###### public void CalculateGeneratedInfo([UnityEngine.MeshFilter[]](http://docs.unity3d.com/ScriptReference/MeshFilter.html) filters, [UnityEngine.SkinnedMeshRenderer[]](http://docs.unity3d.com/ScriptReference/SkinnedMeshRenderer.html) renderers2)

###### private void OnDrawGizmosSelected()

###### protected void LateUpdate()

###### public void InitMeshData([UnityEngine.Rect](http://docs.unity3d.com/ScriptReference/Rect.html) atlasRect, [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) rgbAtlas, [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) xysAtlas, [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) aciAtlas)

###### public void LoadDecorations()

###### public void SaveDecorations()

###### public void ReadMesh(out [UnityEngine.Vector3[]](http://docs.unity3d.com/ScriptReference/Vector3.html) vertices, out int[] triangles)

###### public void RenderMesh([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public string GetLocalizedTitle()

###### public string GetUncheckedLocalizedTitle()

###### public string GetLocalizedDescription()

###### public string GetLocalizedDescriptionShort()

###### public void TerrainUpdated([TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) heightArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) surfaceArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) zoneArea)

###### public void EnsureCellSurface()

###### public void SetCellSurface(int index, [TerrainModify.Surface](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify.Surface) surface)

###### public int GetWidth()

###### public int GetLength()

###### public void SetWidth(int width)

###### public void SetLength(int length)

###### public void GetWidthRange(out int minWidth, out int maxWidth)

###### public void GetLengthRange(out int minLength, out int maxLength)

###### public void GetDecorationArea(out int width, out int length, out float offset)

###### public void GetDecorationDirections(out bool negX, out bool posX, out bool negZ, out bool posZ)

###### public [PrefabAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabAI) GetAI()

###### public [ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) GetService()

###### public [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) GetSubService()

###### public [MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) GetUnlockMilestone()

###### public bool CanBeBuilt()

###### public int GetConstructionCost()

###### public int GetMaintenanceCost()

