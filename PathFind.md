# public class [PathFind](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathFind)
**Base Class**: [MonoBehaviour](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html)  

## Fields
###### public [ThreadProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadProfiler) m_pathfindProfiler

###### public int m_queuedPathFindCount

###### private [Array32](https://github.com/cities-skylines/Assembly-CSharp/wiki/Array32`1)\<[PathUnit](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit)\> m_pathUnits

###### private uint m_queueFirst

###### private uint m_queueLast

###### private uint m_calculating

###### private object m_queueLock

###### private object m_bufferLock

###### private Thread m_pathFindThread

###### private bool m_terminated

###### private int m_bufferMinPos

###### private int m_bufferMaxPos

###### private uint[] m_laneLocation

###### private [Position[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) m_laneTarget

###### private [BufferItem[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathFind.BufferItem) m_buffer

###### private int[] m_bufferMin

###### private int[] m_bufferMax

###### private float m_maxLength

###### private uint m_startLaneA

###### private uint m_startLaneB

###### private uint m_endLaneA

###### private uint m_endLaneB

###### private uint m_vehicleLane

###### private byte m_startOffsetA

###### private byte m_startOffsetB

###### private byte m_vehicleOffset

###### private bool m_isHeavyVehicle

###### private bool m_ignoreBlocked

###### private bool m_stablePath

###### private [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) m_pathRandomizer

###### private uint m_pathFindIndex

###### private [LaneType](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.LaneType) m_laneTypes

###### private [VehicleType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.VehicleType) m_vehicleTypes

## Properties
###### public bool IsAvailable { get; }

## Methods
###### private void Awake()

###### private void OnDestroy()

###### public bool CalculatePath(uint unit, bool skipQueue)

###### public void WaitForAllPaths()

###### private void PathFindImplementation(uint unit, ref [PathUnit](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit) data)

###### private void ProcessItem([BufferItem](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathFind.BufferItem) item, ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) node, byte connectOffset, bool isMiddle)

###### private float CalculateLaneSpeed(byte startOffset, byte endOffset, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) segment, [Lane](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Lane) laneInfo)

###### private void ProcessItem([BufferItem](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathFind.BufferItem) item, ushort targetNode, bool targetDisabled, ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) segment, uint lane, byte offset, byte connectOffset)

###### private bool ProcessItem([BufferItem](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathFind.BufferItem) item, ushort targetNode, ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) segment, ref int currentTargetIndex, byte connectOffset, bool enableVehicle, bool enablePedestrian)

###### private void ProcessItem([BufferItem](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathFind.BufferItem) item, ushort targetNode, ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) segment, byte connectOffset, int laneIndex, uint lane)

###### private void AddBufferItem([BufferItem](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathFind.BufferItem) item, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) target)

###### private void GetLaneDirection([Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) pathPos, out [Direction](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Direction) direction, out [LaneType](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.LaneType) type)

###### private void PathFindThread()

