# public class [AircraftAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/AircraftAI)
**Base Class**: [VehicleAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleAI)  

## Methods
###### public Matrix4x4 CalculateTyreMatrix([Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Flags) flags, ref Vector3 position, ref Quaternion rotation, ref Vector3 scale, ref Matrix4x4 bodyMatrix)

###### public void SimulationStep(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, Vector3 physicsLodRefPos)

###### public void SimulationStep(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, ref [Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) frameData, ushort leaderID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) leaderData, int lodPhysics)

###### private void ReserveSpace(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, bool moving)

###### public void FrameDataUpdated(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, ref [Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) frameData)

###### private static float CalculateMaxSpeed(float targetDistance, float targetSpeed, float maxBraking)

###### protected float CalculateTargetSpeed(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, float speedLimit, float curve)

###### protected void CalculateSegmentPosition(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) nextPosition, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) position, uint laneID, byte offset, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) prevPos, uint prevLaneID, byte prevOffset, out Vector3 pos, out Vector3 dir, out float maxSpeed)

###### protected void CalculateSegmentPosition(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) position, uint laneID, byte offset, out Vector3 pos, out Vector3 dir, out float maxSpeed)

###### public bool CanSpawnAt(Vector3 pos)

###### private static bool CheckOverlap([Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) segment, ushort ignoreVehicle)

###### private static ushort CheckOverlap([Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) segment, ushort ignoreVehicle, ushort otherID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) otherData, ref bool overlap)

###### protected bool StartPathFind(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, Vector3 startPos, Vector3 endPos)

###### protected bool StartPathFind(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, Vector3 startPos, Vector3 endPos, bool startBothWays, bool endBothWays)

###### public bool TrySpawn(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

