# public class [TransportLineAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportLineAI)
**Base Class**: [NetAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetAI)  

## Fields
###### public float m_maxPassengerWaitingDistance

###### public int m_publicTransportAccumulation

###### public float m_publicTransportRadius

###### public [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) m_netService

###### public [VehicleType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.VehicleType) m_vehicleType

## Methods
###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data, [InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data, [InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public void GetPlacementInfoMode(out [InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) mode, out [SubInfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.SubInfoMode) subMode)

###### public void CreateSegment(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data)

###### public void CreateNode(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public void ReleaseNode(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public void GetTransportAccumulation(out int publicTransportAccumulation, out float publicTransportRadius)

###### public void SimulationStep(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data)

###### public void SimulationStep(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public void UpdateNode(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public void UpdateLanes(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data, bool loading)

###### public static bool StartPathFind(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) netService, [VehicleType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.VehicleType) vehicleType, bool skipQueue)

###### private static bool GetStopLane(ref [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) pos, [VehicleType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.VehicleType) vehicleType)

###### public static bool UpdatePath(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) netService, [VehicleType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.VehicleType) vehicleType, bool skipQueue)

###### public static bool CheckNodePosition(ushort nodeID, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) pathPos)

###### public void NearbyLanesUpdated(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public void UpdateLaneConnection(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### private void AddLaneConnection(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data, uint laneID, byte offset)

###### private void RemoveLaneConnection(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public float MaxTransportWaitDistance()

