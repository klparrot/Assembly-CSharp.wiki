# [TerrainManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainManager)
**Base Class**: SimulationManagerBase<[TerrainManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainManager), [TerrainProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainProperties)>  
**Implements**: [IRenderableManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IRenderableManager)  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### public [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) m_tmpSurfaceModified

###### public [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) m_tmpZonesModified

###### private ushort[] m_rawHeights

###### private ushort[] m_finalHeights

###### private ushort[] m_blockHeights

###### private ushort[] m_blockHeights2

###### private TerrainManager.SurfaceCell[] m_rawSurface

###### public int m_detailPatchCount

###### private [WaterSimulation](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterSimulation) m_waterSimulation

###### private [DecorationRenderer](https://github.com/cities-skylines/Assembly-CSharp/wiki/DecorationRenderer) m_decoRenderer

###### private bool m_renderZones

###### private bool m_transparentWater

###### private int m_lastUpdatedPatch

###### private object m_updateLock

###### private ushort[] m_backupHeights

###### private ushort[] m_undoBuffer

###### public int m_modifyingLevel

###### public bool m_modifyingHeights

###### public bool m_modifyingSurface

###### public bool m_modifyingZones

###### public [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) m_heightsModified

###### public [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) m_surfaceModified

###### public [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) m_zonesModified

###### public TerrainPatch[] m_patches

###### public TerrainModify.HeightModification[] m_tempHeights

###### public TerrainManager.SurfaceCell[] m_tempSurface

###### public TerrainModify.ZoneModification[] m_tempZones

###### public ushort[] m_detailHeights

###### public TerrainManager.SurfaceCell[] m_detailSurface

###### public TerrainManager.ZoneCell[] m_detailZones

###### public short[] m_modifiedBlockMinX

###### public short[] m_modifiedBlockMaxX

###### public int ID_MainTex

###### public int ID_SurfaceTexA

###### public int ID_SurfaceTexB

###### public int ID_SurfaceANew

###### public int ID_SurfaceAOld

###### public int ID_SurfaceBNew

###### public int ID_SurfaceBOld

###### public int ID_TerrainHeight

###### public int ID_ZoneLayout

###### public int ID_DecorationDiffuse

###### public int ID_DecorationXYCA

###### public int ID_HeightMapping

###### public int ID_SurfaceMapping

###### public int ID_TerrainMapping

###### public [UnityEngine.MaterialPropertyBlock](http://docs.unity3d.com/ScriptReference/MaterialPropertyBlock.html) m_materialBlock1

###### public [UnityEngine.MaterialPropertyBlock](http://docs.unity3d.com/ScriptReference/MaterialPropertyBlock.html) m_materialBlock2

###### public [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_terrainMaterial

###### public [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_decorationMaterial

###### public [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_waterMaterial

###### public [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_waterTransparentMaterial

###### public int m_terrainLayer

###### public int m_decorationLayer

###### public int m_waterLayer

###### public [TerrainWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainWrapper) m_TerrainWrapper

###### private static FastList<[ITerrainManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ITerrainManager)> m_managers

###### public const float RAW_CELL_SIZE = 16

###### public const float DETAIL_CELL_SIZE = 4

###### public const float TERRAIN_HEIGHT = 1024

###### public const float TERRAIN_LEVEL = 60

###### public const int RAW_RESOLUTION = 1080

###### public const int RAW_MAP_RESOLUTION = 128

###### public const int DETAIL_MAP_RESOLUTION = 512

###### public const int PATCH_RESOLUTION = 9

###### public const int MAX_SUBPATCH_LEVELS = 4

###### public const int DETAIL_RESOLUTION = 480

###### public const int DETAIL_SHIFT = 2

###### public const int MIN_WATER_AMOUNT = 8

## Properties
###### public ushort[] RawHeights { get; }

###### public ushort[] FinalHeights { get; }

###### public ushort[] BackupHeights { get; }

###### public ushort[] UndoBuffer { get; }

###### public ushort[] BlockHeights { get; }

###### public ushort[] BlockHeightTargets { get; }

###### public TerrainManager.SurfaceCell[] RawSurface { get; }

###### public [WaterSimulation](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterSimulation) WaterSimulation { get; }

###### public bool RenderZones { get; set; }

###### public bool TransparentWater { get; set; }

## Methods
###### protected void Awake()

###### private void OnDestroy()

###### private void CreateRelay()

###### private void ReleaseRelay()

###### public static void RegisterTerrainManager([ITerrainManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ITerrainManager) manager)

###### public void InitializeProperties([TerrainProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainProperties) properties)

###### public void DestroyProperties([TerrainProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainProperties) properties)

###### private System.Collections.IEnumerator UpdateTerrainPatch(int index)

###### protected void EndRenderingImpl([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void BeginRenderingImpl([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void BeginOverlayImpl([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void GetSurfaceMapping([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos, out [UnityEngine.Texture](http://docs.unity3d.com/ScriptReference/Texture.html) _SurfaceTexA, out [UnityEngine.Texture](http://docs.unity3d.com/ScriptReference/Texture.html) _SurfaceTexB, out [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) _SurfaceMapping)

###### public void GetHeightMapping([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos, out [UnityEngine.Texture](http://docs.unity3d.com/ScriptReference/Texture.html) _HeightMap, out [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) _HeightMapping, out [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) _SurfaceMapping)

###### public float GetUnlockableTerrainFlatness()

###### public float GetTileFlatness(int x, int z)

###### public [TerrainManager.ZoneCell](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainManager.ZoneCell) GetZoneCell(int x, int z)

###### public [TerrainManager.SurfaceCell](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainManager.SurfaceCell) GetSurfaceCell(int x, int z)

###### public void SetTerrainMaterialProperties([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos, [UnityEngine.MaterialPropertyBlock](http://docs.unity3d.com/ScriptReference/MaterialPropertyBlock.html) materialBlock)

###### public void SetWaterMaterialProperties([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos, [UnityEngine.MaterialPropertyBlock](http://docs.unity3d.com/ScriptReference/MaterialPropertyBlock.html) materialBlock)

###### public void SetWaterMaterialProperties([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos, [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) material)

###### public float CalculateWaterProximity([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float radius, out float velocity)

###### public bool SetDetailedPatch(int x, int z)

###### public bool HasDetailMapping([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos)

###### public void SetHeightMap([UnityEngine.Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) map, int scale)

###### public void SetHeightMap8(byte[] map, int scale)

###### public byte[] GetHeightmap()

###### public void SetHeightMap16(byte[] map)

###### public void SetRawHeightMap(byte[] map)

###### public bool RayCast([ColossalFramework.Math.Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) ray, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) hit)

###### private bool RayCastEdge([ColossalFramework.Math.Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) ray, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) hit)

###### public void CalculateAreaHeight(float minX, float minZ, float maxX, float maxZ, out int min, out int avg, out int max)

###### public float SampleRawHeightSmooth([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos)

###### public float SampleRawHeightSmoothWithWater([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos, bool timeLerp, float waterOffset)

###### public float SampleDetailHeight([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos)

###### public float SampleDetailHeight([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos, out float slopeX, out float slopeZ)

###### public [TerrainManager.SurfaceCell](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainManager.SurfaceCell) SampleDetailSurface([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos)

###### public float SampleRawHeight(float x, float z)

###### public float SampleFinalHeight(float x, float z)

###### public [TerrainManager.SurfaceCell](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainManager.SurfaceCell) SampleRawSurface(float x, float z)

###### public float SampleRawHeightSmooth(float x, float z)

###### public float SampleRawHeightSmoothWithWater(float x, float z, bool timeLerp, float waterOffset)

###### public float GetSurfaceHeight(int x, int z, uint heightFrame, float time, float waterOffset)

###### public float GetSurfaceHeight(int x, int z, WaterSimulation.Cell[] cells, float waterOffset)

###### public bool HasWater([UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) position)

###### public float WaterLevel([UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) position)

###### public bool HasWater([ColossalFramework.Math.Segment2](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment2) segment, float radius)

###### public void CountWaterCoverage([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float maxDistance, out int waterCells, out int water, out int pollution)

###### public bool GetClosestWaterPos(ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float maxDistance)

###### public bool GetShorePos([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) refPos, float maxDistance, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction, out float waterHeight)

###### public bool CalculateWaterFlow([ColossalFramework.Math.Segment2](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment2) segment, float radius, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) flow)

###### public float SampleDetailHeight(float x, float z, out float slopeX, out float slopeZ)

###### public float SampleDetailHeight(float x, float z)

###### public float GetDetailHeight(int x, int z)

###### public static float SmoothSample(float h1, float h2, float h3, float h4, float t)

###### public [TerrainManager.SurfaceCell](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainManager.SurfaceCell) SampleDetailSurface(float x, float z)

###### public static void Managers_TerrainUpdated([TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) heightArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) surfaceArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) zoneArea)

###### public static void Managers_AfterTerrainUpdate([TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) heightArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) surfaceArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) zoneArea)

###### protected void SimulationStepImpl(int subStep)

###### private void RefreshPatchFlatness()

###### public void UpdateData([SimulationManager.UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### public void LateUpdateData([SimulationManager.UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### public void GetData(FastList<[ColossalFramework.IO.IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)> data)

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

