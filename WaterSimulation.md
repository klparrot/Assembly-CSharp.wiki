# public class [WaterSimulation](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterSimulation)
**Base Class**: [MonoBehaviour](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html)  

## Fields
###### public [ThreadProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadProfiler) m_waterProfiler

###### private uint m_simulationFrameIndex

###### private uint m_renderingFrameIndex

###### private uint m_waterFrameIndex

###### private uint m_waterFrameIndex2

###### private [Status](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterSimulation.Status) m_simulationStatus

###### private Thread m_simulationThread

###### private object m_simulationBufferLock

###### private ushort[] m_heightBuffer

###### private ulong[] m_waterExists1

###### private ulong[] m_waterExists2

###### private ulong[] m_waterExists3

###### private int m_bitCells

###### private int m_stepIndex

###### private int m_readLockCount

###### private int m_tempPollutionDisposeRate

###### private int m_finalPollutionDisposeRate

###### private Cell[][] m_waterBuffers

###### public [Color32[][]](http://docs.unity3d.com/ScriptReference/Color32[].html) m_heightMaps

###### public [Color32[][]](http://docs.unity3d.com/ScriptReference/Color32[].html) m_surfaceMapsA

###### public [Color32[][]](http://docs.unity3d.com/ScriptReference/Color32[].html) m_surfaceMapsB

###### public [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[WaterSource](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterSource)\> m_waterSources

###### public float m_currentSeaLevel

###### public float m_nextSeaLevel

###### public bool m_resetWater

###### public const float DEFAULT_SEA_LEVEL = 40

###### public const float MAX_SEA_LEVEL = 500

## Methods
###### public [Cell[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterSimulation.Cell) BeginRead()

###### public void EndRead()

###### private void Awake()

###### public void Initialize(ushort[] heights)

###### private void OnDestroy()

###### public bool WaterExists(int minX, int minZ, int maxX, int maxZ)

###### public bool WaterExists(int x, int z)

###### public void BeginTerrainUpdate(out uint renderingFrameIndex, out uint targetFrameIndex)

###### public void EndTerrainUpdate(uint renderingFrameIndex)

###### public [WaterSource](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterSource) LockWaterSource(ushort source)

###### public void UnlockWaterSource(ushort source, [WaterSource](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterSource) sourceData)

###### public bool CreateWaterSource(out ushort source, [WaterSource](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterSource) sourceData)

###### public void ReleaseWaterSource(ushort source)

###### public void AddPollutionDisposeRate(int delta)

###### public int GetPollutionDisposeRate()

###### public void SimulationStep(int subStep)

###### public void UpdatePatch(int x, int z)

###### public void EnableWaterFlow()

###### private void WaterThread()

###### private void SimulateWater(int pollutionDisposeRate)

###### private bool SetCurrentWaterFrame(uint startFrame, uint waterProgress, uint waterProgress2, uint maxProgress, uint maxProgress2, bool waitRendering)

###### private uint CountWaterExists(int minX, int minZ, int maxX, int maxZ, ulong[] waterExists)

###### private void FillHeightMap(int minX, int minZ, int maxX, int maxZ, [Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) target, int xOffset, int zOffset, [Cell[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterSimulation.Cell) buffer, ulong[] waterExists)

###### private void FillSurfaceMap(int minX, int minZ, int maxX, int maxZ, [Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) targetA, [Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) targetB, int xOffset, int zOffset, [Cell[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterSimulation.Cell) buffer, ulong[] waterExists)

