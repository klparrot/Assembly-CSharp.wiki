# public class [PassengerCarAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/PassengerCarAI)
**Base Class**: [CarAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/CarAI)  

## Methods
###### public Color GetColor(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, [InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public Color GetColor(ushort parkedVehicleID, ref [VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked) data, [InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public string GetLocalizedStatus(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, out [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) target)

###### public string GetLocalizedStatus(ushort parkedVehicleID, ref [VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked) data, out [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) target)

###### public void CreateVehicle(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### public void ReleaseVehicle(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### public void LoadVehicle(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### public void SimulationStep(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, Vector3 physicsLodRefPos)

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

###### public void UpdateBuildingTargetPositions(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, Vector3 refPos, ushort leaderID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) leaderData, ref int index, float minSqrDistance)

###### protected bool StartPathFind(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### protected bool StartPathFind(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, Vector3 startPos, Vector3 endPos, bool startBothWays, bool endBothWays)

###### public bool CanLeave(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### public [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) GetOwnerID(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### public [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) GetTargetID(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### protected bool ParkVehicle(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) pathPos, uint nextPath, int nextPositionIndex, out byte segmentOffset)

###### public void UpdateParkedVehicle(ushort parkedID, ref [VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked) parkedData)

###### private static bool FindParkingSpace(ushort homeID, Vector3 refPos, Vector3 searchDir, ushort segment, float width, float length, out Vector3 parkPos, out Quaternion parkRot, out float parkOffset)

###### private static bool FindParkingSpaceBuilding(ushort homeID, ushort ignoreParked, Vector3 refPos, float width, float length, float maxDistance, out Vector3 parkPos, out Quaternion parkRot)

###### private static bool FindParkingSpaceBuilding(ushort homeID, ushort ignoreParked, ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) building, Vector3 refPos, float width, float length, ref float maxDistance, ref Vector3 parkPos, ref Quaternion parkRot)

###### private static bool FindParkingSpaceProp(ushort ignoreParked, [PropInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo) info, Vector3 position, float angle, bool fixedHeight, Vector3 refPos, float width, float length, ref float maxDistance, ref Vector3 parkPos, ref Quaternion parkRot)

###### private static bool CheckOverlap(ushort ignoreParked, [Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) segment)

###### private static ushort CheckOverlap(ushort ignoreParked, [Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) segment, ushort otherID, ref [VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked) otherData, ref bool overlap)

###### private static bool FindParkingSpaceRoadSide(ushort ignoreParked, ushort requireSegment, Vector3 refPos, float width, float length, out Vector3 parkPos, out Quaternion parkRot, out float parkOffset)

###### private static bool CheckOverlap(ushort ignoreParked, ref [Bezier3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Bezier3) bezier, float offset, float length, out float minPos, out float maxPos)

###### private static ushort CheckOverlap(ushort ignoreParked, ref [Bezier3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Bezier3) bezier, Vector3 pos, Vector3 dir, float offset, float length, ushort otherID, ref [VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked) otherData, ref bool overlap, ref float minPos, ref float maxPos)

