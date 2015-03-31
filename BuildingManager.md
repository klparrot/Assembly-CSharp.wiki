# public class [BuildingManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingManager)
**Base Class**: [SimulationManagerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManagerBase`2)\<[BuildingManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingManager), [BuildingProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingProperties)\>  
**Implements**: [IAudibleManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IAudibleManager)  
**Implements**: [IRenderableManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IRenderableManager)  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  
**Implements**: [ITerrainManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ITerrainManager)  

## Fields
###### public int m_buildingCount

###### public int m_infoCount

###### public bool m_abandonmentDisabled

###### public bool m_firesDisabled

###### public [Array16](https://github.com/cities-skylines/Assembly-CSharp/wiki/Array16`1)\<[Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building)\> m_buildings

###### public ulong[] m_updatedBuildings

###### public bool m_buildingsUpdated

###### public ushort[] m_buildingGrid

###### public ushort[] m_buildingGrid2

###### public [MaterialPropertyBlock](http://docs.unity3d.com/ScriptReference/MaterialPropertyBlock.html) m_materialBlock

###### public int ID_BuildingState

###### public int ID_ObjectIndex

###### public int ID_Color

###### public int ID_BuildingSize

###### public int ID_MainTex

###### public int ID_XYSMap

###### public int ID_ACIMap

###### public int[] ID_BuildingLocations

###### public int[] ID_BuildingStates

###### public int[] ID_ObjectIndices

###### public int[] ID_BuildingColors

###### public int ID_HeightMap

###### public int ID_HeightMapping

###### public int ID_SurfaceMapping

###### public int ID_Speed

###### public int ID_State

###### public [AudioGroup](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioGroup) m_audioGroup

###### public [BuildingCommonCollection](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingCommonCollection) m_common

###### public [BuildingInstanceGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInstanceGuide) m_buildingAbandoned1

###### public [BuildingInstanceGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInstanceGuide) m_buildingAbandoned2

###### public [BuildingOnFireGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingOnFireGuide) m_buildingOnFire

###### public [BuildingInstanceGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInstanceGuide) m_buildingBurned

###### public [BuildingInstanceGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInstanceGuide) m_buildingLevelUp

###### public [GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) m_buildNextToRoad

###### public [GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) m_buildNextToWater

###### public [BuildingInstanceGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInstanceGuide) m_landfillSiteFull

###### public [BuildingInstanceGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInstanceGuide) m_cemeteryFull

###### public [BuildingInstanceGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInstanceGuide) m_landfillSiteEmpty

###### public [BuildingInstanceGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInstanceGuide) m_cemeteryEmpty

###### public [GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) m_windTurbinePlacement

###### public [GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) m_harborPlacement

###### public [Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) m_lastBuildingProblems

###### public [Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) m_currentBuildingProblems

###### public [Environment](https://github.com/cities-skylines/Assembly-CSharp/wiki/CityNameGroups.Environment) m_cityNameGroups

###### public [LevelUpWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/LevelUpWrapper) m_LevelUpWrapper

###### public [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_lodRgbAtlas

###### public [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_lodXysAtlas

###### public [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_lodAciAtlas

###### private ushort[] m_areaBuildings

###### private bool m_areaBuildingsDirty

###### private [FastList`1[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1) m_serviceBuildings

###### private [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<ushort\> m_outsideConnections

###### private [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_highlightMesh

###### private [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_highlightMaterial

###### private int m_buildingLayer

###### private int m_colorUpdateMin

###### private int m_colorUpdateMax

###### private object m_colorUpdateLock

###### public const float BUILDINGGRID_CELL_SIZE = 64

###### public const int BUILDINGGRID_RESOLUTION = 270

###### public const int MAX_BUILDING_COUNT = 32768

###### public const int MAX_OUTSIDE_CONNECTIONS = 4

###### public const int MAX_MAP_BUILDINGS = 8192

###### public const int MAX_ASSET_BUILDINGS = 64

## Methods
###### private static int GetAreaIndex([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level, int width, int length)

###### protected void Awake()

###### private void OnDestroy()

###### private void CreateRelay()

###### private void ReleaseRelay()

###### public void InitializeProperties([BuildingProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingProperties) properties)

###### public void DestroyProperties([BuildingProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingProperties) properties)

###### private void RefreshUnlocks()

###### public bool UpdateColorMap([Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) colorMap)

###### protected void BeginRenderingImpl([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void EndRenderingImpl([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void BeginOverlayImpl([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void InitRenderData()

###### private IEnumerator InitRenderDataImpl()

###### private void CreateHighlightMesh()

###### protected void PlayAudioImpl([ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo)

###### public void CalculateServiceProximity([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float radius, float[] serviceProximity, float[] subServiceProximity)

###### public float SampleSmoothHeight([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos, [Layer](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Layer) layers)

###### public bool CheckLimits()

###### public bool CreateBuilding(out ushort building, ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) randomizer, [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float angle, int length, uint buildIndex)

###### public void ReleaseBuilding(ushort building)

###### public [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) GetRandomBuildingInfo(ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) r, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level, int width, int length)

###### public void AddServiceBuilding(ushort building, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service)

###### public void RemoveServiceBuilding(ushort building, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service)

###### public [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<ushort\> GetServiceBuildings([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service)

###### public void AddOutsideConnection(ushort buildingID)

###### public void RemoveOutsideConnection(ushort buildingID)

###### public [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<ushort\> GetOutsideConnections()

###### private void InitializeBuilding(ushort building, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### private void AddToGrid(ushort building, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### private void AddToGrid2(ushort building, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### private void RemoveFromGrid(ushort building, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### private void RemoveFromGrid2(ushort building, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### private void ReleaseBuildingImplementation(ushort building, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### private void ReleasePaths(ushort building, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### private void ReleaseWaterSource(ushort building, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### public void RelocateBuilding(ushort building, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float angle)

###### private void RelocateBuildingImpl(ushort building, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float angle)

###### public void UpdateBuilding(ushort building)

###### public void UpdateBuildingRenderer(ushort building, bool updateGroup)

###### public void UpdateBuildingRenderer(ushort building, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, bool updateGroup)

###### public void UpdateBuildingInfo(ushort building, [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) newInfo)

###### public void UpdateParkingSpaces(ushort building, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### public void UpdateBuildingInfo(ushort building, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) newInfo)

###### private int GetLayers([BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info, ushort building)

###### public void UpdateNotifications(ushort building, [Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) oldProblems, [Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) newProblems)

###### private void UpdateBuilding(ushort building, float minX, float minZ, float maxX, float maxZ)

###### public bool OverlapQuad([Quad2](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Quad2) quad, float minY, float maxY, [Layer](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Layer) layers, ushort ignoreBuilding, ushort ignoreNode1, ushort ignoreNode2)

###### public bool OverlapQuad([Quad2](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Quad2) quad, float minY, float maxY, [Layer](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Layer) layers, ushort ignoreBuilding, ushort ignoreNode1, ushort ignoreNode2, ulong[] buildingMask)

###### public ushort GetWalkingBuilding([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos)

###### public ushort FindBuilding([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, float maxDistance, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building.Flags) flagsRequired, [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building.Flags) flagsForbidden)

###### private bool IgnoreOverlap(ushort buildingIndex, ushort ignoreBuilding, ushort ignoreNode1, ushort ignoreNode2)

###### public bool RayCast([Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) ray, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Layer](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Layer) itemLayers, [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building.Flags) ignoreFlags, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) hit, out ushort buildingIndex)

###### public void UpdateFlags(ushort building, [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building.Flags) changeMask)

###### protected void SimulationStepImpl(int subStep)

###### public void CheckAllMilestones()

###### public void TerrainUpdated([TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) heightArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) surfaceArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) zoneArea)

###### public void AfterTerrainUpdate([TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) heightArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) surfaceArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) zoneArea)

###### public void ZonesUpdated(float minX, float minZ, float maxX, float maxZ)

###### private void RefreshAreaBuildings()

###### public IEnumerator\<bool\> SetBuildingName(ushort building, string name)

###### public bool CalculateGroupData(int groupX, int groupZ, int layer, ref int vertexCount, ref int triangleCount, ref int objectCount, ref [VertexArrays](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.VertexArrays) vertexArrays)

###### public void PopulateGroupData(int groupX, int groupZ, int layer, ref int vertexIndex, ref int triangleIndex, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) groupPosition, [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) data, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max, ref float maxRenderDistance, ref float maxInstanceDistance, ref bool requireSurfaceMaps)

###### public void UpdateData([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### public void GetData([FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)\> data)

###### public void UpdateBuildingColors(ushort building)

###### public void UpdateBuildingColors(ushort min, ushort max)

###### public void UpdateBuildingColors()

###### public void CalculateOutsideConnectionCount([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, out int incoming, out int outgoing)

###### public string GetDefaultBuildingName(ushort building, [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) caller)

###### public string GetBuildingName(ushort building, [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) caller)

###### private string GenerateName(ushort building, [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) caller)

###### string ISimulationManager.GetName()

###### [ThreadProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadProfiler) ISimulationManager.GetSimulationProfiler()

###### void ISimulationManager.SimulationStep(int subStep)

###### string IRenderableManager.GetName()

###### [DrawCallData](https://github.com/cities-skylines/Assembly-CSharp/wiki/DrawCallData) IRenderableManager.GetDrawCallData()

###### void IRenderableManager.BeginRendering([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.EndRendering([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.BeginOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.EndOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.UndergroundOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IAudibleManager.PlayAudio([ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo)

