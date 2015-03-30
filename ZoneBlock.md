# [ZoneBlock](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneBlock)
**Base Class**: System.ValueType  

## Fields
###### public uint m_flags

###### public uint m_buildIndex

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_position

###### public float m_angle

###### public ulong m_valid

###### public ulong m_shared

###### public ulong m_occupied1

###### public ulong m_occupied2

###### public ulong m_zone1

###### public ulong m_zone2

###### public ushort m_nextGridBlock

###### public const uint FLAG_CREATED = 1

###### public const uint FLAG_DELETED = 2

###### public const uint FLAG_ROWS = 65280

###### public const uint COLUMN_COUNT = 4

## Properties
###### public int RowCount { get; set; }

## Methods
###### private ulong OverlapQuad([ColossalFramework.Math.Quad2](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Quad2) quad)

###### private void CalculateImplementation1(ushort blockID, ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data, ref ulong valid, float minX, float minZ, float maxX, float maxZ)

###### public void CalculateBlock1(ushort blockID)

###### private void CalculateImplementation2(ushort blockID, ref [ZoneBlock](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneBlock) other, ref ulong valid, ref ulong shared, float minX, float minZ, float maxX, float maxZ)

###### public void CalculateBlock2(ushort blockID)

###### private void CalculateImplementation3(ushort blockID, [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) building, ref ulong occupied1, ref ulong occupied2, ref ulong zone1, ref ulong zone2, float minX, float minZ, float maxX, float maxZ)

###### public void CalculateBlock3(ushort blockID)

###### public void UpdateBlock(ushort blockID)

###### public void RefreshZoning(ushort blockID)

###### public float PointDistanceSq([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) point, float minDistanceSq)

###### public bool SetZone(int x, int z, [ItemClass.Zone](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Zone) zone)

###### public [ItemClass.Zone](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Zone) GetZone(int x, int z)

###### public bool IsOccupied1(int x, int z)

###### public bool IsOccupied2(int x, int z)

###### public void ZonesUpdated(ushort blockID, float minX, float minZ, float maxX, float maxZ)

###### private void CheckBlock(ref [ZoneBlock](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneBlock) other, int[] xBuffer, [ItemClass.Zone](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Zone) zone, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) startPos, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) xDir, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) zDir, [ColossalFramework.Math.Quad2](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Quad2) quad)

###### private bool IsGoodPlace([UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) position)

###### public void SimulationStep(ushort blockID)

###### public static void GetIndustryType([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, out [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, out [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

