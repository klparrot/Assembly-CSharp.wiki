# [NetLane](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetLane)
**Base Class**: System.ValueType  

## Fields
###### public [ColossalFramework.Math.Bezier3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Bezier3) m_bezier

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
###### public void RefreshInstance(uint laneID, [NetInfo.Lane](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Lane) laneInfo, bool invert, ref [RenderManager.Instance](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.Instance) data, ref int propIndex)

###### public void RenderInstance([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, uint laneID, [NetInfo.Lane](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Lane) laneInfo, [NetNode.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode.Flags) startFlags, [NetNode.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode.Flags) endFlags, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) startColor, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) endColor, float startAngle, float endAngle, bool invert, int layerMask, [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) objectIndex, ref [RenderManager.Instance](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.Instance) data, ref int propIndex)

###### public void ReserveSpace(float len)

###### public bool ReserveSpace(float len, ushort reserveID)

###### public bool CheckSpace(float len)

###### public bool CheckSpace(float len, ushort ignoreID)

###### public void GetClosestPosition([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) point, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, out float laneOffset)

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) CalculatePosition(float laneOffset)

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) CalculateDirection(float laneOffset)

###### public void CalculatePositionAndDirection(float laneOffset, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction)

###### public void CalculateStopPositionAndDirection(float laneOffset, float stopOffset, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction)

###### public float UpdateLength()

###### public [ColossalFramework.Math.Bezier3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Bezier3) GetSubCurve(float laneOffset0, float laneOffset1)

###### public bool CalculateGroupData(uint laneID, [NetInfo.Lane](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Lane) laneInfo, [NetNode.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode.Flags) startFlags, [NetNode.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode.Flags) endFlags, bool invert, int layer, ref int vertexCount, ref int triangleCount, ref int objectCount, ref [RenderGroup.VertexArrays](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.VertexArrays) vertexArrays, ref bool hasProps)

###### public void PopulateGroupData(uint laneID, [NetInfo.Lane](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Lane) laneInfo, [NetNode.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode.Flags) startFlags, [NetNode.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode.Flags) endFlags, bool invert, int layer, ref int vertexIndex, ref int triangleIndex, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) groupPosition, [RenderGroup.MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) data, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max, ref float maxRenderDistance, ref float maxInstanceDistance, ref bool hasProps)

