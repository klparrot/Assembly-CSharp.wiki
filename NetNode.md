# [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode)
**Base Class**: System.ValueType  

## Fields
###### public [UnityEngine.Bounds](http://docs.unity3d.com/ScriptReference/Bounds.html) m_bounds

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_position

###### public [NetNode.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode.Flags) m_flags

###### public [Notification.Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) m_problems

###### public uint m_buildIndex

###### public uint m_lane

###### public ushort m_segment0

###### public ushort m_segment1

###### public ushort m_segment2

###### public ushort m_segment3

###### public ushort m_segment4

###### public ushort m_segment5

###### public ushort m_segment6

###### public ushort m_segment7

###### public ushort m_building

###### public ushort m_transportLine

###### public ushort m_nextLaneNode

###### public ushort m_nextBuildingNode

###### public ushort m_nextGridNode

###### public ushort m_tempCounter

###### public ushort m_finalCounter

###### public ushort m_infoIndex

###### public byte m_laneOffset

###### public byte m_elevation

###### public byte m_heightOffset

###### public byte m_connectCount

###### public byte m_maxWaitTime

###### public byte m_coverage

## Properties
###### public [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) Info { get; set; }

## Methods
###### public void RenderInstance([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ushort nodeID, int layerMask)

###### private int CalculateRendererCount([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info)

###### private void RenderInstance([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ushort nodeID, [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, int iter, [NetNode.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode.Flags) flags, ref uint instanceIndex, ref [RenderManager.Instance](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.Instance) data)

###### public static void RenderLod([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, [NetInfo.Node](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Node) nodeData)

###### private void RefreshEndData(ushort nodeID, [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, uint instanceIndex, ref [RenderManager.Instance](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.Instance) data)

###### private void RefreshBendData(ushort nodeID, [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, uint instanceIndex, ref [RenderManager.Instance](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.Instance) data)

###### private void RefreshJunctionData(ushort nodeID, [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, uint instanceIndex)

###### private void RefreshJunctionData(ushort nodeID, int segmentIndex, [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, ushort nodeSegment, ushort nodeSegment2, ref uint instanceIndex, ref [RenderManager.Instance](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.Instance) data)

###### private void RefreshJunctionData(ushort nodeID, int segmentIndex, ushort nodeSegment, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) centerPos, ref uint instanceIndex, ref [RenderManager.Instance](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.Instance) data)

###### public bool AddSegment(ushort segment)

###### public bool RemoveSegment(ushort segment)

###### public int CountSegments()

###### public ushort GetSegment(int index)

###### public void CalculateNode(ushort nodeID)

###### public void UpdateBuilding(ushort nodeID, [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) newBuilding, float heightOffset)

###### private bool TestNodeBuilding(ushort nodeID, [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float angle)

###### public void CountLanes(ushort nodeID, ushort ignoreSegment, [NetInfo.LaneType](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.LaneType) laneTypes, [VehicleInfo.VehicleType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.VehicleType) vehicleTypes, bool onePerSegment, ref int forward, ref int backward)

###### public void CountLanes(ushort nodeID, ushort ignoreSegment, [NetInfo.Direction](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Direction) directions, [NetInfo.LaneType](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.LaneType) laneTypes, [VehicleInfo.VehicleType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.VehicleType) vehicleTypes, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction, ref int left, ref int forward, ref int right, ref int left2, ref int forward2, ref int right2)

###### public void UpdateLaneConnection(ushort nodeID)

###### public void UpdateBounds(ushort nodeID)

###### public void UpdateNode(ushort nodeID)

###### private void CheckHeightOffset(ushort nodeID)

###### public void TerrainUpdated(ushort nodeID, float minX, float minZ, float maxX, float maxZ)

###### public void AfterTerrainUpdate(ushort nodeID, float minX, float minZ, float maxX, float maxZ)

###### public bool RayCast([ColossalFramework.Math.Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) ray, float snapElevation, out float t, out float targetSqr)

###### public static ushort FindOwnerBuilding(ushort nodeID, float maxDistance)

###### public bool CalculateGroupData(ushort nodeID, int layer, ref int vertexCount, ref int triangleCount, ref int objectCount, ref [RenderGroup.VertexArrays](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.VertexArrays) vertexArrays)

###### public static void CalculateGroupData([NetInfo.Node](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Node) nodeInfo, ref int vertexCount, ref int triangleCount, ref int objectCount, ref [RenderGroup.VertexArrays](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.VertexArrays) vertexArrays)

###### public void PopulateGroupData(ushort nodeID, int groupX, int groupZ, int layer, ref int vertexIndex, ref int triangleIndex, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) groupPosition, [RenderGroup.MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) data, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max, ref float maxRenderDistance, ref float maxInstanceDistance, ref bool requireSurfaceMaps)

###### public static void PopulateGroupData([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, [NetInfo.Node](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Node) nodeInfo, [UnityEngine.Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) leftMatrix, [UnityEngine.Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) rightMatrix, [UnityEngine.Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) leftMatrixB, [UnityEngine.Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) rightMatrixB, [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) meshScale, [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) centerPos, [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) sideScale, [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) objectIndex, ref int vertexIndex, ref int triangleIndex, [RenderGroup.MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) data, ref bool requireSurfaceMaps)

###### public static void PopulateGroupData([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, [NetInfo.Node](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Node) nodeInfo, [UnityEngine.Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) leftMatrix, [UnityEngine.Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) rightMatrix, [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) meshScale, [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) objectIndex, ref int vertexIndex, ref int triangleIndex, [RenderGroup.MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) data, ref bool requireSurfaceMaps)

