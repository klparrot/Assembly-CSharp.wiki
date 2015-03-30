# public class [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea)

## Fields
###### public int m_x

###### public int m_z

###### public int m_resolution

###### public int m_minX

###### public int m_maxX

###### public int m_minZ

###### public int m_maxZ

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_min

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_max

###### public short[] m_limits

## Constructors
###### public TerrainArea(int x, int z, int resolution)

## Methods
###### public void Reset()

###### public void UpdateBounds()

###### public void GetLimitsX(int z, out int minX, out int maxX)

###### public void GetLimitsZ(int x, out int minZ, out int maxZ)

###### public void AddArea(int minX, int minZ, int maxX, int maxZ)

###### public void AddArea([TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) area)

