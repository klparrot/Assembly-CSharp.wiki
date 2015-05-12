# public class [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo)
**Base Class**: [MonoBehaviour](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html)  

**Subclasses**: 
* [BuildingInfoBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfoBase)
* [CitizenInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInfo)
* [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo)
* [PropInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo)
* [TransportInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportInfo)
* [TreeInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeInfo)
* [VehicleInfoBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfoBase)

## Fields
###### public int m_prefabDataIndex

###### public int m_prefabDataLayer

###### public bool m_prefabInitialized

###### public bool m_instanceNeeded

###### public bool m_instanceChanged

###### public [PrefabPool](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabPool) m_instancePool

###### public [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) m_instanceID

###### public [UITextureAtlas](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureAtlas) m_Atlas

###### public string m_Thumbnail

###### public [UITextureAtlas](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureAtlas) m_InfoTooltipAtlas

###### public string m_InfoTooltipThumbnail

###### public int m_UIPriority

###### protected string m_UICategory

###### protected string m_UIEditorCategory

###### public static string kSameAsGameCategory

###### public static string kDefaultCategory

###### private static [GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) m_instancePoolRoot

## Properties
###### public string category { get; }

###### public string editorCategory { get; }

## Constructors
###### static PrefabInfo()

## Methods
###### public void InitializePrefab()

###### public void TempInitializePrefab()

###### public void DestroyPrefab()

###### public void InitializePrefabInstance()

###### public void DestroyPrefabInstance()

###### public void UpdatePrefabInstances()

###### protected void LateUpdate()

###### public T ObtainPrefabInstance([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, int maxCount)

###### protected void ReleasePrefabInstance()

###### private void CreateInstancePool()

###### private void ReleaseInstancePool()

###### private static [Transform](http://docs.unity3d.com/ScriptReference/Transform.html) GetInstancePoolRoot()

###### public void LoadDecorations()

###### public void SaveDecorations()

###### public void ReadMesh(out [Vector3[]](http://docs.unity3d.com/ScriptReference/Vector3.html) vertices, out int[] triangles)

###### public void RenderMesh([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public string GetLocalizedTitle()

###### public string GetUncheckedLocalizedTitle()

###### public string GetLocalizedDescription()

###### public string GetLocalizedDescriptionShort()

###### public string GetLocalizedTooltip()

###### public void CheckReferences()

###### public void RefreshLevelOfDetail()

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
