# public class [TerrainWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainWrapper)
**Implements**: [ITerrain](https://github.com/cities-skylines/ICities/wiki/ICities.ITerrain)  

## Fields
###### private [TerrainManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainManager) m_terrainManager

###### private List\<[ITerrainExtension](https://github.com/cities-skylines/ICities/wiki/ICities.ITerrainExtension)\> m_TerrainExtensions

## Properties
###### public [IManagers](https://github.com/cities-skylines/ICities/wiki/ICities.IManagers) managers { get; }

###### public int heightMapResolution { get; }

###### public float cellSize { get; }

## Constructors
###### public TerrainWrapper([TerrainManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainManager) terrainManager)

## Methods
###### private void GetImplementations()

###### public void Release()

###### private void OnTerrainExtensionsCreated()

###### private void OnTerrainExtensionsReleased()

###### public void OnAfterHeightsModified(float minX, float minZ, float maxX, float maxZ)

###### public float RawToHeight(ushort rawHeight)

###### public ushort HeightToRaw(float height)

###### public void PositionToHeightMapCoord(float x, float z, out int heightX, out int heightZ)

###### public void HeightMapCoordToPosition(int heightX, int heightZ, out float x, out float z)

###### public void GetHeights(int heightX, int heightZ, int heightWidth, int heightLength, ushort[] rawHeights)

###### public void SetHeights(int heightX, int heightZ, int heightWidth, int heightLength, ushort[] rawHeights)

###### public float SampleTerrainHeight(float x, float z)

###### public float SampleWaterHeight(float x, float z)

