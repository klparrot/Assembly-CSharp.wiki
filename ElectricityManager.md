# public class [ElectricityManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ElectricityManager)
**Base Class**: [SimulationManagerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManagerBase`2)\<[ElectricityManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ElectricityManager), [ElectricityProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/ElectricityProperties)\>  
**Implements**: [IRenderableManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IRenderableManager)  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### private [Cell[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/ElectricityManager.Cell) m_electricityGrid

###### private [PulseGroup[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/ElectricityManager.PulseGroup) m_pulseGroups

###### private [PulseUnit[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/ElectricityManager.PulseUnit) m_pulseUnits

###### private ushort[] m_nodeGroups

###### private [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_electricityTexture

###### private int m_pulseGroupCount

###### private int m_pulseUnitStart

###### private int m_pulseUnitEnd

###### private int m_processedCells

###### private int m_conductiveCells

###### private bool m_canContinue

###### private bool m_refreshGrid

###### private int m_modifiedX1

###### private int m_modifiedZ1

###### private int m_modifiedX2

###### private int m_modifiedZ2

###### private bool m_electricityMapVisible

###### public const float ELECTRICITYGRID_CELL_SIZE = 38,25

###### public const int ELECTRICITYGRID_RESOLUTION = 256

###### public const int MAX_PULSE_GROUPS = 1024

###### public const int CONDUCTIVITY_LIMIT = 64

## Properties
###### public bool ElectricityMapVisible { get; set; }

## Methods
###### protected void Awake()

###### private void OnDestroy()

###### private void UpdateElectricityMapping()

###### protected void EndRenderingImpl([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### private void UpdateTexture()

###### public void AreaModified(int minX, int minZ, int maxX, int maxZ)

###### public int TryDumpElectricity([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, int rate, int max)

###### private int TryDumpElectricity(int x, int z, int rate, int max)

###### public int TryFetchElectricity([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, int rate, int max)

###### public void CheckElectricity([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, out bool electricity)

###### public bool CheckConductivity([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos)

###### private ushort GetRootGroup(ushort group)

###### private void MergeGroups(ushort root, ushort merged)

###### private void ConductToCell(ref [Cell](https://github.com/cities-skylines/Assembly-CSharp/wiki/ElectricityManager.Cell) cell, ushort group, int x, int z, int limit)

###### private void ConductToCells(ushort group, float worldX, float worldZ)

###### private void ConductToNode(ushort nodeIndex, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) node, ushort group, float minX, float minZ, float maxX, float maxZ)

###### private void ConductToNodes(ushort group, int cellX, int cellZ)

###### private void UpdateNodeElectricity(int nodeID, int value)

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

