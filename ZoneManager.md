# public class [ZoneManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneManager)
**Base Class**: [SimulationManagerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManagerBase`2)\<[ZoneManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneManager), [ZoneProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneProperties)\>  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  
**Implements**: [ITerrainManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ITerrainManager)  

## Fields
###### public int m_blockCount

###### public bool m_fullDemand

###### public [Array16](https://github.com/cities-skylines/Assembly-CSharp/wiki/Array16`1)\<[ZoneBlock](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneBlock)\> m_blocks

###### public [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[ZoneBlock](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneBlock)\> m_cachedBlocks

###### public ulong[] m_updatedBlocks

###### public bool m_blocksUpdated

###### public ushort[] m_zoneGrid

###### public int[] m_tmpXBuffer

###### public [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_zoneMaterial

###### public int m_residentialDemand

###### public int m_commercialDemand

###### public int m_workplaceDemand

###### public int m_actualResidentialDemand

###### public int m_actualCommercialDemand

###### public int m_actualWorkplaceDemand

###### public short[] m_goodAreaFound

###### public uint m_lastBuildIndex

###### public [ZoneTypeGuide[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneTypeGuide) m_zoneNotUsed

###### public [ZoneTypeGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneTypeGuide) m_zoneDemandResidential

###### public [ZoneTypeGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneTypeGuide) m_zoneDemandCommercial

###### public [ZoneTypeGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneTypeGuide) m_zoneDemandWorkplace

###### public [GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) m_optionsNotUsed

###### public [GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) m_zonesNotUsed

###### public [DemandWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/DemandWrapper) m_DemandWrapper

###### public const int MAX_BLOCK_COUNT = 32768

###### public const int MAX_MAP_BLOCKS = 16384

###### public const int MAX_ASSET_BLOCKS = 4096

###### public const float ZONEGRID_CELL_SIZE = 64

###### public const int ZONEGRID_RESOLUTION = 150

## Methods
###### protected void Awake()

###### private void OnDestroy()

###### private void CreateRelay()

###### private void ReleaseRelay()

###### public void InitializeProperties([ZoneProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneProperties) properties)

###### public void DestroyProperties([ZoneProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneProperties) properties)

###### public bool CheckLimits()

###### public bool CreateBlock(out ushort block, ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) randomizer, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float angle, int rows, uint buildIndex)

###### private void InitializeBlock(ushort block, ref [ZoneBlock](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneBlock) data)

###### public void ReleaseBlock(ushort block)

###### private void ReleaseBlockImplementation(ushort block, ref [ZoneBlock](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneBlock) data)

###### public void UpdateBlock(ushort block)

###### public void UpdateBlocks(float minX, float minZ, float maxX, float maxZ)

###### public void CheckSpace(ushort block, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float angle, int width, int length, ref ulong space1, ref ulong space2, ref ulong space3, ref ulong space4)

###### public bool CheckSpace([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float angle, int width, int length, out int offset)

###### public int GetIncomingResidentDemand()

###### private int CalculateIncomingResidentDemand(ref [District](https://github.com/cities-skylines/Assembly-CSharp/wiki/District) districtData)

###### private int CalculateResidentialDemand(ref [District](https://github.com/cities-skylines/Assembly-CSharp/wiki/District) districtData)

###### private int CalculateCommercialDemand(ref [District](https://github.com/cities-skylines/Assembly-CSharp/wiki/District) districtData)

###### private int CalculateWorkplaceDemand(ref [District](https://github.com/cities-skylines/Assembly-CSharp/wiki/District) districtData)

###### private void UpdateDemand(ref int demand, int target)

###### protected void SimulationStepImpl(int subStep)

###### public void TerrainUpdated([TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) heightArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) surfaceArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) zoneArea)

###### public void GetData([FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)\> data)

###### public void UpdateData([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### string ISimulationManager.GetName()

###### [ThreadProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadProfiler) ISimulationManager.GetSimulationProfiler()

###### void ISimulationManager.SimulationStep(int subStep)

