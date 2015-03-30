# public class [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo)
**Base Class**: [BuildingInfoBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfoBase)  

## Fields
###### public [ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) m_class

###### public [MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) m_UnlockMilestone

###### public [Placement](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Placement) m_placementStyle

###### public [Availability](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Availability) m_availableIn

###### public bool m_AssetEditorTemplate

###### public [PlacementMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo.PlacementMode) m_placementMode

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

###### public Vector2[] m_pavementAreas

###### public [Surface[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify.Surface) m_cellSurfaces

###### public [Prop[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo.Prop) m_props

###### public [MeshInfo[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo.MeshInfo) m_subMeshes

###### public [PathInfo[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo.PathInfo) m_paths

###### public [AudioInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioInfo) m_customLoopSound

###### public [BuildingAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingAI) m_buildingAI

###### public Color m_color0

###### public Color m_color1

###### public Color m_color2

###### public Color m_color3

###### public [BuildingTypeGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingTypeGuide) m_notUsedGuide

###### public float m_renderSize

###### public Vector3 m_centerOffset

###### public bool m_lodMissing

###### public bool m_hasParkingSpaces

###### public int m_treeLayers

###### public [Prop[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo.Prop) m_enterDoors

###### public [Prop[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo.Prop) m_exitDoors

###### public [Prop[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo.Prop) m_specialPlaces

###### public float m_maxPropDistance

###### public float m_maxHeightOffset

###### public Vector3 m_size

###### public bool m_hasPedestrianPaths

###### public [SavedBool](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedBool) m_unlocked

###### public bool m_alreadyUnlocked

###### private Animator m_animator

###### private Renderer[] m_renderers

###### public static bool m_renderFloors

###### private static Material m_propDecalSceneMaterial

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

###### public void SetRenderParameters(Vector3 position, Quaternion rotation, Vector4 buildingState, Vector4 objectIndex, float active, Color color)

###### public void SetRenderParameters(Vector3 position, Quaternion rotation, Vector4 buildingState, Vector4 objectIndex, int state, Color color)

###### public void CheckReferences()

###### public void CalculateGeneratedInfo()

###### public void CalculateGeneratedInfo(MeshFilter[] filters, SkinnedMeshRenderer[] renderers2)

###### private void OnDrawGizmosSelected()

###### protected void LateUpdate()

###### public void InitMeshData(Rect atlasRect, Texture2D rgbAtlas, Texture2D xysAtlas, Texture2D aciAtlas)

###### public void LoadDecorations()

###### public void SaveDecorations()

###### public void ReadMesh(out Vector3[] vertices, out int[] triangles)

###### public void RenderMesh([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public string GetLocalizedTitle()

###### public string GetUncheckedLocalizedTitle()

###### public string GetLocalizedDescription()

###### public string GetLocalizedDescriptionShort()

###### public void TerrainUpdated([TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) heightArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) surfaceArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) zoneArea)

###### public void EnsureCellSurface()

###### public void SetCellSurface(int index, [Surface](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify.Surface) surface)

###### public int GetWidth()

###### public int GetLength()

###### public void SetWidth(int width)

###### public void SetLength(int length)

###### public void GetWidthRange(out int minWidth, out int maxWidth)

###### public void GetLengthRange(out int minLength, out int maxLength)

###### public void GetDecorationArea(out int width, out int length, out float offset)

###### public void GetDecorationDirections(out bool negX, out bool posX, out bool negZ, out bool posZ)

###### public [PrefabAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabAI) GetAI()

###### public [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) GetService()

###### public [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) GetSubService()

###### public [MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) GetUnlockMilestone()

###### public bool CanBeBuilt()

###### public int GetConstructionCost()

###### public int GetMaintenanceCost()

