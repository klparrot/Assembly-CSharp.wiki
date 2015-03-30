# public struct [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment)
**Base Class**: ValueType  

## Fields
###### public Bounds m_bounds

###### public Vector3 m_startDirection

###### public Vector3 m_endDirection

###### public [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment.Flags) m_flags

###### public float m_averageLength

###### public uint m_buildIndex

###### public uint m_modifiedIndex

###### public uint m_lanes

###### public uint m_path

###### public ushort m_startNode

###### public ushort m_endNode

###### public ushort m_blockStartLeft

###### public ushort m_blockStartRight

###### public ushort m_blockEndLeft

###### public ushort m_blockEndRight

###### public ushort m_trafficBuffer

###### public ushort m_startLeftSegment

###### public ushort m_startRightSegment

###### public ushort m_endLeftSegment

###### public ushort m_endRightSegment

###### public ushort m_infoIndex

###### public ushort m_nextGridSegment

###### public byte m_trafficDensity

###### public byte m_trafficLightState0

###### public byte m_trafficLightState1

###### public byte m_cornerAngleStart

###### public byte m_cornerAngleEnd

###### public byte m_fireCoverage

## Properties
###### public [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) Info { get; set; }

## Methods
###### public void RenderInstance([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ushort segmentID, int layerMask)

###### private void RenderInstance([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ushort segmentID, int layerMask, [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, ref [Instance](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.Instance) data)

###### public static void RenderLod([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, [Segment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Segment) segmentData)

###### public static float SampleTerrainHeight([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, Vector3 worldPos, bool timeLerp)

###### public Vector3 FindDirection(ushort segmentID, ushort nodeID)

###### public void CalculateSegment(ushort segmentID)

###### public void UpdateBounds(ushort segmentID)

###### public void UpdateSegment(ushort segmentID)

###### public void CountLanes(ushort segmentID, [LaneType](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.LaneType) laneTypes, [VehicleType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.VehicleType) vehicleTypes, ref int forward, ref int backward)

###### public void CountLanes(ushort segmentID, [Direction](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Direction) directions, [LaneType](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.LaneType) laneTypes, [VehicleType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.VehicleType) vehicleTypes, Vector3 direction, ref int left, ref int forward, ref int right, ref int left2, ref int forward2, ref int right2)

###### public void UpdateLanes(ushort segmentID, bool loading)

###### public void UpdateZones(ushort segmentID)

###### public void TerrainUpdated(ushort segmentID, float minX, float minZ, float maxX, float maxZ)

###### public bool OverlapQuad(ushort segmentID, [Quad2](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Quad2) quad, float minY, float maxY)

###### public bool RayCast([Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) ray, float snapElevation, out float t, out float targetSqr)

###### public static ushort FindOwnerBuilding(ushort segmentID, float maxDistance)

###### public void AddTraffic(int amount)

###### public Vector3 GetClosestPosition(Vector3 point)

###### public void GetClosestPositionAndDirection(Vector3 point, out Vector3 pos, out Vector3 dir)

###### public bool GetClosestLane(uint refLane, [LaneType](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.LaneType) laneTypes, [VehicleType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.VehicleType) vehicleTypes, out uint laneID, out [Lane](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Lane) laneInfo)

###### public bool GetClosestLane(int refIndex, [LaneType](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.LaneType) laneTypes, [VehicleType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.VehicleType) vehicleTypes, out int laneIndex, out uint laneID)

###### public bool GetClosestLanePosition(Vector3 point, [LaneType](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.LaneType) laneTypes, [VehicleType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.VehicleType) vehicleTypes, out Vector3 position, out int laneIndex, out float laneOffset)

###### public bool GetClosestLanePosition(Vector3 point, [LaneType](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.LaneType) laneTypes, [VehicleType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.VehicleType) vehicleTypes, out Vector3 positionA, out int laneIndexA, out float laneOffsetA, out Vector3 positionB, out int laneIndexB, out float laneOffsetB)

###### public void GetClosestZoneBlock(Vector3 point, ref float distanceSq, ref ushort block)

###### public Vector3 GetClosestPosition(Vector3 point, Vector3 direction)

###### public static bool IsStraight(Vector3 startPos, Vector3 startDir, Vector3 endPos, Vector3 endDir)

###### public static bool IsStraight(Vector3 startPos, Vector3 startDir, Vector3 endPos, Vector3 endDir, out float distance)

###### public static void CalculateMiddlePoints(Vector3 startPos, Vector3 startDir, Vector3 endPos, Vector3 endDir, bool smoothStart, bool smoothEnd, out Vector3 middlePos1, out Vector3 middlePos2)

###### public static void CalculateMiddlePoints(Vector3 startPos, Vector3 startDir, Vector3 endPos, Vector3 endDir, bool smoothStart, bool smoothEnd, out Vector3 middlePos1, out Vector3 middlePos2, out float distance)

###### public static Matrix4x4 CalculateControlMatrix(Vector3 startPos, Vector3 middlePos1, Vector3 middlePos2, Vector3 endPos, Vector3 startPosB, Vector3 middlePosB1, Vector3 middlePosB2, Vector3 endPosB, Vector3 transform, float vScale)

###### public void UpdateStartSegments(ushort segmentID)

###### public void UpdateEndSegments(ushort segmentID)

###### public void GetLeftAndRightSegments(ushort nodeID, out ushort leftSegment, out ushort rightSegment)

###### public ushort GetLeftSegment(ushort nodeID)

###### public ushort GetRightSegment(ushort nodeID)

###### public void GetLeftAndRightLanes(ushort nodeID, [LaneType](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.LaneType) laneTypes, [VehicleType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.VehicleType) vehicleTypes, int refIndex, out int leftIndex, out int rightIndex, out uint leftLane, out uint rightLane)

###### public Vector3 GetDirection(ushort nodeID)

###### public void CalculateCorner(ushort segmentID, bool heightOffset, bool start, bool leftSide, out Vector3 cornerPos, out Vector3 cornerDirection, out bool smooth)

###### public static void CalculateCorner([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, Vector3 startPos, Vector3 endPos, Vector3 startDir, Vector3 endDir, [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) extraInfo1, Vector3 extraEndPos1, Vector3 extraStartDir1, Vector3 extraEndDir1, [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) extraInfo2, Vector3 extraEndPos2, Vector3 extraStartDir2, Vector3 extraEndDir2, ushort ignoreSegmentID, ushort startNodeID, bool heightOffset, bool leftSide, out Vector3 cornerPos, out Vector3 cornerDirection, out bool smooth)

###### public bool CalculateGroupData(ushort segmentID, int layer, ref int vertexCount, ref int triangleCount, ref int objectCount, ref [VertexArrays](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.VertexArrays) vertexArrays)

###### public static void CalculateGroupData([Segment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Segment) segmentInfo, ref int vertexCount, ref int triangleCount, ref int objectCount, ref [VertexArrays](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.VertexArrays) vertexArrays)

###### public void PopulateGroupData(ushort segmentID, int layer, ref int vertexIndex, ref int triangleIndex, Vector3 groupPosition, [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) data, ref Vector3 min, ref Vector3 max, ref float maxRenderDistance, ref float maxInstanceDistance, ref bool requireSurfaceMaps)

###### public static void PopulateGroupData([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, [Segment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Segment) segmentInfo, Matrix4x4 leftMatrix, Matrix4x4 rightMatrix, Vector4 meshScale, Vector4 objectIndex, ref int vertexIndex, ref int triangleIndex, [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) data, ref bool requireSurfaceMaps)

