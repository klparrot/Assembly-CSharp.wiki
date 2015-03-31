# public class [TerrainManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainManager)
**Base Class**: [SimulationManagerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManagerBase`2)\<[TerrainManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainManager), [TerrainProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainProperties)\>  
**Implements**: [IRenderableManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IRenderableManager)  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### public [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) m_tmpSurfaceModified

###### public [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) m_tmpZonesModified

###### private ushort[] m_rawHeights

###### private ushort[] m_finalHeights

###### private ushort[] m_blockHeights

###### private ushort[] m_blockHeights2

###### private [SurfaceCell[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainManager.SurfaceCell) m_rawSurface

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

###### public [TerrainPatch[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainPatch) m_patches

###### public [HeightModification[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify.HeightModification) m_tempHeights

###### public [SurfaceCell[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainManager.SurfaceCell) m_tempSurface

###### public [ZoneModification[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify.ZoneModification) m_tempZones

###### public ushort[] m_detailHeights

###### public [SurfaceCell[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainManager.SurfaceCell) m_detailSurface

###### public [ZoneCell[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainManager.ZoneCell) m_detailZones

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

###### public [MaterialPropertyBlock](http://docs.unity3d.com/ScriptReference/MaterialPropertyBlock.html) m_materialBlock1

###### public [MaterialPropertyBlock](http://docs.unity3d.com/ScriptReference/MaterialPropertyBlock.html) m_materialBlock2

###### public [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_terrainMaterial

###### public [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_decorationMaterial

###### public [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_waterMaterial

###### public [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_waterTransparentMaterial

###### public int m_terrainLayer

###### public int m_decorationLayer

###### public int m_waterLayer

###### public [TerrainWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainWrapper) m_TerrainWrapper

###### private static [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[ITerrainManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ITerrainManager)\> m_managers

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

###### public [SurfaceCell[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainManager.SurfaceCell) RawSurface { get; }

###### public [WaterSimulation](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterSimulation) WaterSimulation { get; }

###### public bool RenderZones { get; set; }

###### public bool TransparentWater { get; set; }

## Constructors
###### static TerrainManager()

## Methods
###### protected void Awake()

###### private void OnDestroy()

###### private void CreateRelay()

###### private void ReleaseRelay()

###### public static void RegisterTerrainManager([ITerrainManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ITerrainManager) manager)

###### public void InitializeProperties([TerrainProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainProperties) properties)

###### public void DestroyProperties([TerrainProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainProperties) properties)

###### private IEnumerator UpdateTerrainPatch(int index)

###### protected void EndRenderingImpl([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void BeginRenderingImpl([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void BeginOverlayImpl([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void GetSurfaceMapping([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos, out [Texture](http://docs.unity3d.com/ScriptReference/Texture.html) _SurfaceTexA, out [Texture](http://docs.unity3d.com/ScriptReference/Texture.html) _SurfaceTexB, out [Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) _SurfaceMapping)

###### public void GetHeightMapping([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos, out [Texture](http://docs.unity3d.com/ScriptReference/Texture.html) _HeightMap, out [Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) _HeightMapping, out [Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) _SurfaceMapping)

###### public float GetUnlockableTerrainFlatness()

###### public float GetTileFlatness(int x, int z)

###### public [ZoneCell](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainManager.ZoneCell) GetZoneCell(int x, int z)

###### public [SurfaceCell](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainManager.SurfaceCell) GetSurfaceCell(int x, int z)

###### public void SetTerrainMaterialProperties([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos, [MaterialPropertyBlock](http://docs.unity3d.com/ScriptReference/MaterialPropertyBlock.html) materialBlock)

###### public void SetWaterMaterialProperties([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos, [MaterialPropertyBlock](http://docs.unity3d.com/ScriptReference/MaterialPropertyBlock.html) materialBlock)

###### public void SetWaterMaterialProperties([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos, [Material](http://docs.unity3d.com/ScriptReference/Material.html) material)

###### public float CalculateWaterProximity([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float radius, out float velocity)

###### public bool SetDetailedPatch(int x, int z)

###### public bool HasDetailMapping([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos)

###### public void SetHeightMap([Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) map, int scale)

###### public void SetHeightMap8(byte[] map, int scale)

###### public byte[] GetHeightmap()

###### public void SetHeightMap16(byte[] map)

###### public void SetRawHeightMap(byte[] map)

###### public bool RayCast([Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) ray, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) hit)

###### private bool RayCastEdge([Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) ray, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) hit)

###### public void CalculateAreaHeight(float minX, float minZ, float maxX, float maxZ, out int min, out int avg, out int max)

###### public float SampleRawHeightSmooth([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos)

###### public float SampleRawHeightSmoothWithWater([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos, bool timeLerp, float waterOffset)

###### public float SampleDetailHeight([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos)

###### public float SampleDetailHeight([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos, out float slopeX, out float slopeZ)

###### public [SurfaceCell](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainManager.SurfaceCell) SampleDetailSurface([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos)

###### public float SampleRawHeight(float x, float z)

###### public float SampleFinalHeight(float x, float z)

###### public [SurfaceCell](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainManager.SurfaceCell) SampleRawSurface(float x, float z)

###### public float SampleRawHeightSmooth(float x, float z)

###### public float SampleRawHeightSmoothWithWater(float x, float z, bool timeLerp, float waterOffset)

###### public float GetSurfaceHeight(int x, int z, uint heightFrame, float time, float waterOffset)

###### public float GetSurfaceHeight(int x, int z, [Cell[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterSimulation.Cell) cells, float waterOffset)

###### public bool HasWater([Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) position)

###### public float WaterLevel([Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) position)

###### public bool HasWater([Segment2](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment2) segment, float radius)

###### public void CountWaterCoverage([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float maxDistance, out int waterCells, out int water, out int pollution)

###### public bool GetClosestWaterPos(ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float maxDistance)

###### public bool GetShorePos([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) refPos, float maxDistance, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction, out float waterHeight)

###### public bool CalculateWaterFlow([Segment2](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment2) segment, float radius, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) flow)

###### public float SampleDetailHeight(float x, float z, out float slopeX, out float slopeZ)

###### public float SampleDetailHeight(float x, float z)

###### public float GetDetailHeight(int x, int z)

###### public static float SmoothSample(float h1, float h2, float h3, float h4, float t)

###### public [SurfaceCell](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainManager.SurfaceCell) SampleDetailSurface(float x, float z)

###### public static void Managers_TerrainUpdated([TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) heightArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) surfaceArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) zoneArea)

###### public static void Managers_AfterTerrainUpdate([TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) heightArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) surfaceArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) zoneArea)

###### protected void SimulationStepImpl(int subStep)

###### private void RefreshPatchFlatness()

###### public void UpdateData([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### public void LateUpdateData([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### public void GetData([FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)\> data)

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

