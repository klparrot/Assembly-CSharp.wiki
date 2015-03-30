# public class [ShipAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/ShipAI)
**Base Class**: [VehicleAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleAI)  

## Fields
###### public [TransportInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportInfo) m_transportInfo

###### private [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) m_underwaterMeshData

## Methods
###### public [Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) CalculateBodyMatrix([Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Flags) flags, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, ref [Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) rotation, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) scale, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) swayPosition)

###### public [Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) CalculateTyreMatrix([Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Flags) flags, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, ref [Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) rotation, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) scale, ref [Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) bodyMatrix)

###### public [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) GetEffectMeshData()

###### public void CreateVehicle(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### public void SimulationStep(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) physicsLodRefPos)

###### public void SimulationStep(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, ref [Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) frameData, ushort leaderID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) leaderData, int lodPhysics)

###### public void FrameDataUpdated(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, ref [Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) frameData)

###### private void ReserveSpace(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, ref [Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) frameData, bool moving)

###### private void CheckOtherVehicles(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, ref [Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) frameData, ref float maxSpeed, ref bool blocked, float maxDistance, float maxBraking, int lodPhysics)

###### private ushort CheckOtherVehicle(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, ref [Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) frameData, ref float maxSpeed, ref bool blocked, float maxBraking, ushort otherID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) otherData, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max, int lodPhysics)

###### public bool CanSpawnAt([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos)

###### private static bool CheckOverlap([Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) segment, ushort ignoreVehicle)

###### private static ushort CheckOverlap([Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) segment, ushort ignoreVehicle, ushort otherID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) otherData, ref bool overlap)

###### protected void UpdatePathTargetPositions(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) refPos, ushort leaderID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) leaderData, ref int index, float minSqrDistanceA, float minSqrDistanceB, float minSqrDistanceC)

###### private static float CalculateMaxSpeed(float targetDistance, float targetSpeed, float maxBraking)

###### protected void CalculateSegmentPosition(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) nextPosition, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) position, uint laneID, byte offset, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) prevPos, uint prevLaneID, byte prevOffset, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) dir, out float maxSpeed)

###### protected void CalculateSegmentPosition(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) position, uint laneID, byte offset, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) dir, out float maxSpeed)

###### protected bool StartPathFind(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startPos, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endPos)

###### protected bool StartPathFind(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startPos, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endPos, bool startBothWays, bool endBothWays)

###### public bool TrySpawn(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

