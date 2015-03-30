# public class [PassengerCarAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/PassengerCarAI)
**Base Class**: [CarAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/CarAI)  

## Methods
###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, [InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort parkedVehicleID, ref [VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked) data, [InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public string GetLocalizedStatus(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, out [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) target)

###### public string GetLocalizedStatus(ushort parkedVehicleID, ref [VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked) data, out [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) target)

###### public void CreateVehicle(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### public void ReleaseVehicle(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### public void LoadVehicle(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### public void SimulationStep(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) physicsLodRefPos)

###### public void SimulationStep(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, ref [Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) frameData, ushort leaderID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) leaderData, int lodPhysics)

###### public void SetSource(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, ushort sourceBuilding)

###### public void SetTarget(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, ushort targetBuilding)

###### public void BuildingRelocated(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, ushort building)

###### private void RemoveTarget(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### private bool ArriveAtTarget(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### private void UnloadPassengers(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### private ushort GetDriverInstance(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### protected float CalculateTargetSpeed(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, float speedLimit, float curve)

###### public bool ArriveAtDestination(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### public void UpdateBuildingTargetPositions(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) refPos, ushort leaderID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) leaderData, ref int index, float minSqrDistance)

###### protected bool StartPathFind(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### protected bool StartPathFind(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startPos, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endPos, bool startBothWays, bool endBothWays)

###### public bool CanLeave(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### public [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) GetOwnerID(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### public [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) GetTargetID(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### protected bool ParkVehicle(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) pathPos, uint nextPath, int nextPositionIndex, out byte segmentOffset)

###### public void UpdateParkedVehicle(ushort parkedID, ref [VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked) parkedData)

###### private static bool FindParkingSpace(ushort homeID, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) refPos, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) searchDir, ushort segment, float width, float length, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) parkPos, out [Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) parkRot, out float parkOffset)

###### private static bool FindParkingSpaceBuilding(ushort homeID, ushort ignoreParked, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) refPos, float width, float length, float maxDistance, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) parkPos, out [Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) parkRot)

###### private static bool FindParkingSpaceBuilding(ushort homeID, ushort ignoreParked, ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) building, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) refPos, float width, float length, ref float maxDistance, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) parkPos, ref [Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) parkRot)

###### private static bool FindParkingSpaceProp(ushort ignoreParked, [PropInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo) info, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float angle, bool fixedHeight, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) refPos, float width, float length, ref float maxDistance, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) parkPos, ref [Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) parkRot)

###### private static bool CheckOverlap(ushort ignoreParked, [Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) segment)

###### private static ushort CheckOverlap(ushort ignoreParked, [Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) segment, ushort otherID, ref [VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked) otherData, ref bool overlap)

###### private static bool FindParkingSpaceRoadSide(ushort ignoreParked, ushort requireSegment, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) refPos, float width, float length, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) parkPos, out [Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) parkRot, out float parkOffset)

###### private static bool CheckOverlap(ushort ignoreParked, ref [Bezier3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Bezier3) bezier, float offset, float length, out float minPos, out float maxPos)

###### private static ushort CheckOverlap(ushort ignoreParked, ref [Bezier3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Bezier3) bezier, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) dir, float offset, float length, ushort otherID, ref [VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked) otherData, ref bool overlap, ref float minPos, ref float maxPos)

