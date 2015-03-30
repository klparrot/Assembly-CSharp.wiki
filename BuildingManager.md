# [BuildingManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingManager)
**Base Class**: SimulationManagerBase<[BuildingManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingManager), [BuildingProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingProperties)>  
**Implements**: [IAudibleManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IAudibleManager)  
**Implements**: [IRenderableManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IRenderableManager)  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  
**Implements**: [ITerrainManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ITerrainManager)  

## Fields
###### public int m_buildingCount

###### public int m_infoCount

###### public bool m_abandonmentDisabled

###### public bool m_firesDisabled

###### public Array16<[Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building)> m_buildings

###### public ulong[] m_updatedBuildings

###### public bool m_buildingsUpdated

###### public ushort[] m_buildingGrid

###### public ushort[] m_buildingGrid2

###### public [UnityEngine.MaterialPropertyBlock](http://docs.unity3d.com/ScriptReference/MaterialPropertyBlock.html) m_materialBlock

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

###### public [Notification.Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) m_lastBuildingProblems

###### public [Notification.Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) m_currentBuildingProblems

###### public [CityNameGroups.Environment](https://github.com/cities-skylines/Assembly-CSharp/wiki/CityNameGroups.Environment) m_cityNameGroups

###### public [LevelUpWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/LevelUpWrapper) m_LevelUpWrapper

###### public [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_lodRgbAtlas

###### public [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_lodXysAtlas

###### public [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_lodAciAtlas

###### private ushort[] m_areaBuildings

###### private bool m_areaBuildingsDirty

###### private FastList`1[System.UInt16][] m_serviceBuildings

###### private FastList<ushort> m_outsideConnections

###### private [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_highlightMesh

###### private [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_highlightMaterial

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
###### private static int GetAreaIndex([ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level, int width, int length)

###### protected void Awake()

###### private void OnDestroy()

###### private void CreateRelay()

###### private void ReleaseRelay()

###### public void InitializeProperties([BuildingProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingProperties) properties)

###### public void DestroyProperties([BuildingProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingProperties) properties)

###### private void RefreshUnlocks()

###### public bool UpdateColorMap([UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) colorMap)

###### protected void BeginRenderingImpl([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void EndRenderingImpl([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void BeginOverlayImpl([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void InitRenderData()

###### private System.Collections.IEnumerator InitRenderDataImpl()

###### private void CreateHighlightMesh()

###### protected void PlayAudioImpl([AudioManager.ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo)

###### public void CalculateServiceProximity([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float radius, float[] serviceProximity, float[] subServiceProximity)

###### public float SampleSmoothHeight([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos, [ItemClass.Layer](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Layer) layers)

###### public bool CheckLimits()

###### public bool CreateBuilding(out ushort building, ref [ColossalFramework.Math.Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) randomizer, [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float angle, int length, uint buildIndex)

###### public void ReleaseBuilding(ushort building)

###### public [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) GetRandomBuildingInfo(ref [ColossalFramework.Math.Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) r, [ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level, int width, int length)

###### public void AddServiceBuilding(ushort building, [ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service)

###### public void RemoveServiceBuilding(ushort building, [ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service)

###### public FastList<ushort> GetServiceBuildings([ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service)

###### public void AddOutsideConnection(ushort buildingID)

###### public void RemoveOutsideConnection(ushort buildingID)

###### public FastList<ushort> GetOutsideConnections()

###### private void InitializeBuilding(ushort building, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### private void AddToGrid(ushort building, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### private void AddToGrid2(ushort building, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### private void RemoveFromGrid(ushort building, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### private void RemoveFromGrid2(ushort building, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### private void ReleaseBuildingImplementation(ushort building, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### private void ReleasePaths(ushort building, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### private void ReleaseWaterSource(ushort building, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### public void RelocateBuilding(ushort building, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float angle)

###### private void RelocateBuildingImpl(ushort building, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float angle)

###### public void UpdateBuilding(ushort building)

###### public void UpdateBuildingRenderer(ushort building, bool updateGroup)

###### public void UpdateBuildingRenderer(ushort building, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, bool updateGroup)

###### public void UpdateBuildingInfo(ushort building, [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) newInfo)

###### public void UpdateParkingSpaces(ushort building, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### public void UpdateBuildingInfo(ushort building, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) newInfo)

###### private int GetLayers([BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info, ushort building)

###### public void UpdateNotifications(ushort building, [Notification.Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) oldProblems, [Notification.Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) newProblems)

###### private void UpdateBuilding(ushort building, float minX, float minZ, float maxX, float maxZ)

###### public bool OverlapQuad([ColossalFramework.Math.Quad2](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Quad2) quad, float minY, float maxY, [ItemClass.Layer](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Layer) layers, ushort ignoreBuilding, ushort ignoreNode1, ushort ignoreNode2)

###### public bool OverlapQuad([ColossalFramework.Math.Quad2](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Quad2) quad, float minY, float maxY, [ItemClass.Layer](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Layer) layers, ushort ignoreBuilding, ushort ignoreNode1, ushort ignoreNode2, ulong[] buildingMask)

###### public ushort GetWalkingBuilding([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos)

###### public ushort FindBuilding([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, float maxDistance, [ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Building.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building.Flags) flagsRequired, [Building.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building.Flags) flagsForbidden)

###### private bool IgnoreOverlap(ushort buildingIndex, ushort ignoreBuilding, ushort ignoreNode1, ushort ignoreNode2)

###### public bool RayCast([ColossalFramework.Math.Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) ray, [ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Layer](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Layer) itemLayers, [Building.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building.Flags) ignoreFlags, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) hit, out ushort buildingIndex)

###### public void UpdateFlags(ushort building, [Building.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building.Flags) changeMask)

###### protected void SimulationStepImpl(int subStep)

###### public void CheckAllMilestones()

###### public void TerrainUpdated([TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) heightArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) surfaceArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) zoneArea)

###### public void AfterTerrainUpdate([TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) heightArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) surfaceArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) zoneArea)

###### public void ZonesUpdated(float minX, float minZ, float maxX, float maxZ)

###### private void RefreshAreaBuildings()

###### public System.Collections.Generic.IEnumerator<bool> SetBuildingName(ushort building, string name)

###### public bool CalculateGroupData(int groupX, int groupZ, int layer, ref int vertexCount, ref int triangleCount, ref int objectCount, ref [RenderGroup.VertexArrays](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.VertexArrays) vertexArrays)

###### public void PopulateGroupData(int groupX, int groupZ, int layer, ref int vertexIndex, ref int triangleIndex, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) groupPosition, [RenderGroup.MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) data, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max, ref float maxRenderDistance, ref float maxInstanceDistance, ref bool requireSurfaceMaps)

###### public void UpdateData([SimulationManager.UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### public void GetData(FastList<[ColossalFramework.IO.IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)> data)

###### public void UpdateBuildingColors(ushort building)

###### public void UpdateBuildingColors(ushort min, ushort max)

###### public void UpdateBuildingColors()

###### public void CalculateOutsideConnectionCount([ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, out int incoming, out int outgoing)

###### public string GetDefaultBuildingName(ushort building, [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) caller)

###### public string GetBuildingName(ushort building, [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) caller)

###### private string GenerateName(ushort building, [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) caller)

###### string ISimulationManager.GetName()

###### [ThreadProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadProfiler) ISimulationManager.GetSimulationProfiler()

###### void ISimulationManager.SimulationStep(int subStep)

###### string IRenderableManager.GetName()

###### [DrawCallData](https://github.com/cities-skylines/Assembly-CSharp/wiki/DrawCallData) IRenderableManager.GetDrawCallData()

###### void IRenderableManager.BeginRendering([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.EndRendering([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.BeginOverlay([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.EndOverlay([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.UndergroundOverlay([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IAudibleManager.PlayAudio([AudioManager.ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo)

