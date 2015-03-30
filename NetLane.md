# public struct [NetLane](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetLane)
**Base Class**: ValueType  

## Fields
###### public [Bezier3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Bezier3) m_bezier

###### public float m_length

###### public float m_curve

###### public uint m_nextLane

###### public ushort m_flags

###### public ushort m_segment

###### public ushort m_nodes

###### public ushort m_lastReserveID

###### public byte m_firstTarget

###### public byte m_lastTarget

###### public byte m_reservedPrev

###### public byte m_reservedNext

###### public byte m_reservedFrame

## Methods
###### public void RefreshInstance(uint laneID, [Lane](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Lane) laneInfo, bool invert, ref [Instance](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.Instance) data, ref int propIndex)

###### public void RenderInstance([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, uint laneID, [Lane](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Lane) laneInfo, [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode.Flags) startFlags, [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode.Flags) endFlags, Color startColor, Color endColor, float startAngle, float endAngle, bool invert, int layerMask, Vector4 objectIndex, ref [Instance](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.Instance) data, ref int propIndex)

###### public void ReserveSpace(float len)

###### public bool ReserveSpace(float len, ushort reserveID)

###### public bool CheckSpace(float len)

###### public bool CheckSpace(float len, ushort ignoreID)

###### public void GetClosestPosition(Vector3 point, out Vector3 position, out float laneOffset)

###### public Vector3 CalculatePosition(float laneOffset)

###### public Vector3 CalculateDirection(float laneOffset)

###### public void CalculatePositionAndDirection(float laneOffset, out Vector3 position, out Vector3 direction)

###### public void CalculateStopPositionAndDirection(float laneOffset, float stopOffset, out Vector3 position, out Vector3 direction)

###### public float UpdateLength()

###### public [Bezier3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Bezier3) GetSubCurve(float laneOffset0, float laneOffset1)

###### public bool CalculateGroupData(uint laneID, [Lane](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Lane) laneInfo, [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode.Flags) startFlags, [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode.Flags) endFlags, bool invert, int layer, ref int vertexCount, ref int triangleCount, ref int objectCount, ref [VertexArrays](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.VertexArrays) vertexArrays, ref bool hasProps)

###### public void PopulateGroupData(uint laneID, [Lane](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Lane) laneInfo, [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode.Flags) startFlags, [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode.Flags) endFlags, bool invert, int layer, ref int vertexIndex, ref int triangleIndex, Vector3 groupPosition, [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) data, ref Vector3 min, ref Vector3 max, ref float maxRenderDistance, ref float maxInstanceDistance, ref bool hasProps)

