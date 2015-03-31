# public class [ZoneManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneManager)
**Base Class**: [SimulationManagerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManagerBase`2)\<[ZoneManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneManager), [ZoneProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneProperties)\>  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  
**Implements**: [ITerrainManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ITerrainManager)  

## Fields
###### public int m_blockCount

###### public bool m_fullDemand

###### public [Array16](https://github.com/cities-skylines/Assembly-CSharp/wiki/Array16`1)\<[ZoneBlock](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneBlock)\> m_blocks
All actual zone blocks.

###### public [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[ZoneBlock](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneBlock)\> m_cachedBlocks

###### public ulong[] m_updatedBlocks
Bitmask of updated zone blocks. The size of this array is ```MAX_BLOCK_COUNT / 64```.

###### public bool m_blocksUpdated

###### public ushort[] m_zoneGrid
A lookup table used to map a position to ```m_blocks```. One grid location can hold multiple zone blocks, using ```ZoneBlock.m_nextGridBlock``` until the function returns ```0``` will get you all block ids.

###### public int[] m_tmpXBuffer

###### public [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_zoneMaterial

###### public int m_residentialDemand
Global residential demand.

###### public int m_commercialDemand
Global commercial demand.

###### public int m_workplaceDemand
Global industrial/office demand.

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
Wrapper for demand calculation in a zone, allows mods to implement [IDemandExtension](https://github.com/cities-skylines/ICities/wiki/ICities.IDemandExtension) to manage custom demands.

###### public const int MAX_BLOCK_COUNT = 32768
The maximum amount of zones that can be created at any single time.

###### public const int MAX_MAP_BLOCKS = 16384
The maximum number of zone blocks usable in the map editor.

###### public const int MAX_ASSET_BLOCKS = 4096
The maximum number of zone blocks usable in the asset editor.

###### public const float ZONEGRID_CELL_SIZE = 64
The size of an individual element in ```m_zoneGrid```, see below for calculations.

###### public const int ZONEGRID_RESOLUTION = 150
The width and height of ```m_zoneGrid```, the position of a single zone block can be calculated with 

```
int x = (int)(((double)vector.x - 46.0) / ZONEGRID_CELL_SIZE + ZONEGRID_RESOLUTION / 2.0f);
int y = (int)(((double)vector.y - 46.0) / ZONEGRID_CELL_SIZE + ZONEGRID_RESOLUTION / 2.0f);
ushort cellId = ZoneManager.instance1.m_zoneGrid[y * ZONEGRID_RESOLUTION + x];
```

Since multiple zone blocks can exist within one grid cell, this is typically used in a pattern:

```
while(cellId != 0)
{
	ZoneBlock block = m_blocks.m_buffer[cellId];
	// ... some more
	cellId = block.m_nextGridBlock;
}
```

## Methods
###### protected void Awake()

###### private void OnDestroy()

###### private void CreateRelay()
Creates an instance of [DemandWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/DemandWrapper) if none exists.

###### private void ReleaseRelay()
Destroys the instance of [DemandWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/DemandWrapper) if any exists.

###### public void InitializeProperties([ZoneProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneProperties) properties)

###### public void DestroyProperties([ZoneProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneProperties) properties)

###### public bool CheckLimits()
Returns ```true``` if the amount of zone blocks is under the maximum amount for the respective game type (either ```MAX_BLOCK_COUNT```, ```MAX_MAP_BLOCKS``` or ```MAX_ASSET_BLOCKS```).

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
Returns the name of the ```GameObject``` associated with this instance.

###### [ThreadProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadProfiler) ISimulationManager.GetSimulationProfiler()

###### void ISimulationManager.SimulationStep(int subStep)

