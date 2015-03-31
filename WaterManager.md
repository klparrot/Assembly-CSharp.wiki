# public class [WaterManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterManager)
**Base Class**: [SimulationManagerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManagerBase`2)\<[WaterManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterManager), [WaterProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterProperties)\>  
**Implements**: [IRenderableManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IRenderableManager)  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### public [Node[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterManager.Node) m_nodeData

###### private [Cell[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterManager.Cell) m_waterGrid

###### private [PulseGroup[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterManager.PulseGroup) m_waterPulseGroups

###### private [PulseGroup[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterManager.PulseGroup) m_sewagePulseGroups

###### private [PulseUnit[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterManager.PulseUnit) m_waterPulseUnits

###### private [PulseUnit[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterManager.PulseUnit) m_sewagePulseUnits

###### private [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_waterTexture

###### private int m_waterPulseGroupCount

###### private int m_waterPulseUnitStart

###### private int m_waterPulseUnitEnd

###### private int m_sewagePulseGroupCount

###### private int m_sewagePulseUnitStart

###### private int m_sewagePulseUnitEnd

###### private int m_processedCells

###### private int m_conductiveCells

###### private bool m_canContinue

###### private bool m_refreshGrid

###### private int m_modifiedX1

###### private int m_modifiedZ1

###### private int m_modifiedX2

###### private int m_modifiedZ2

###### private bool m_waterMapVisible

###### private [Camera](http://docs.unity3d.com/ScriptReference/Camera.html) m_undergroundCamera

###### public [BuildingTypeGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingTypeGuide) m_drainPipeMissingGuide

###### public [BuildingTypeGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingTypeGuide) m_waterPumpMissingGuide

###### public const float WATERGRID_CELL_SIZE = 38,25

###### public const int WATERGRID_RESOLUTION = 256

###### public const int MAX_PULSE_GROUPS = 1024

###### public const int CONDUCTIVITY_LIMIT = 96

## Properties
###### public bool WaterMapVisible { get; set; }

## Methods
###### protected void Awake()

###### private void OnDestroy()

###### public void InitializeProperties([WaterProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterProperties) properties)

###### public void DestroyProperties([WaterProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterProperties) properties)

###### private void UpdateWaterMapping()

###### protected void EndRenderingImpl([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### private void UpdateTexture()

###### public void AreaModified(int minX, int minZ, int maxX, int maxZ)

###### public int TryDumpWater(ushort node, int rate, int max, byte waterPollution)

###### public int TryDumpSewage([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, int rate, int max)

###### private bool TryDumpSewageImpl([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, int x, int z, int rate, int max, ref int result)

###### public int TryFetchWater([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, int rate, int max, ref byte waterPollution)

###### private bool TryFetchWaterImpl([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, int x, int z, int rate, int max, ref int result, ref byte waterPollution)

###### public int TryFetchSewage(ushort node, int rate, int max)

###### public void CheckWater([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, out bool water, out bool sewage, out byte waterPollution)

###### private bool CheckWaterImpl([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, int x, int z, out bool water, out bool sewage, out byte waterPollution)

###### private ushort GetRootWaterGroup(ushort group)

###### private ushort GetRootSewageGroup(ushort group)

###### private void MergeWaterGroups(ushort root, ushort merged)

###### private void MergeSewageGroups(ushort root, ushort merged)

###### private void ConductWaterToCell(ref [Cell](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterManager.Cell) cell, ushort group, int x, int z)

###### private void ConductSewageToCell(ref [Cell](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterManager.Cell) cell, ushort group, int x, int z)

###### private void ConductWaterToCells(ushort group, float worldX, float worldZ, float radius)

###### private void ConductSewageToCells(ushort group, float worldX, float worldZ, float radius)

###### private void ConductWaterToNode(ushort nodeIndex, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) node, ushort group)

###### private void ConductSewageToNode(ushort nodeIndex, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) node, ushort group)

###### private void UpdateNodeWater(int nodeID, int water, int sewage)

###### protected void SimulationStepImpl(int subStep)

###### public void UpdateGrid(float minX, float minZ, float maxX, float maxZ)

###### public void GetData([FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)\> data)

###### public void UpdateData([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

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

