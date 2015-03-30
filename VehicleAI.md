# public class [VehicleAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleAI)
**Base Class**: [PrefabAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabAI)  

## Fields
###### public [VehicleInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo) m_info

## Methods
###### public void InitializeAI()

###### public void ReleaseAI()

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, [InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort parkedVehicleID, ref [VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked) data, [InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public [Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) CalculateBodyMatrix([Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Flags) flags, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, ref [Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) rotation, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) scale, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) swayPosition)

###### public [Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) CalculateBodyMatrix([Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked.Flags) flags, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, ref [Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) rotation)

###### public [Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) CalculateTyreMatrix([Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Flags) flags, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, ref [Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) rotation, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) scale, ref [Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) bodyMatrix)

###### public [Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) CalculateTyreMatrix([Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked.Flags) flags, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, ref [Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) rotation, ref [Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) bodyMatrix)

###### public string GetLocalizedStatus(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, out [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) target)

###### public string GetLocalizedStatus(ushort parkedVehicleID, ref [VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked) data, out [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) target)

###### public void GetBufferStatus(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, out string localeKey, out int current, out int max)

###### public bool GetProgressStatus(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, out float current, out float max)

###### public [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) GetEffectMeshData()

###### public void CreateVehicle(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### public void ReleaseVehicle(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### public void SimulationStep(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) physicsLodRefPos)

###### public void SimulationStep(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, ushort leaderID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) leaderData, int lodPhysics)

###### public void FrameDataUpdated(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, ref [Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) frameData)

###### public void SimulationStep(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, ref [Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) frameData, ushort leaderID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) leaderData, int lodPhysics)

###### public void LoadVehicle(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### public void SetSource(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, ushort sourceBuilding)

###### public void SetTarget(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, ushort targetBuilding)

###### public void BuildingRelocated(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, ushort building)

###### public void SetTransportLine(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, ushort transportLine)

###### public void StartTransfer(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, [TransferReason](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferReason) material, [TransferOffer](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferOffer) offer)

###### public void GetSize(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, out int size, out int max)

###### protected void UpdatePathTargetPositions(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) refPos, ref int index, int max, float minSqrDistanceA, float minSqrDistanceB)

###### protected void UpdateNodeTargetPos(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) nodeData, ref [Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) targetPos, int index)

###### public void UpdateBuildingTargetPositions(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) refPos, ushort leaderID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) leaderData, ref int index, float minSqrDistance)

###### public bool ArriveAtDestination(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### protected void ArrivingToDestination(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### protected bool NeedChangeVehicleType(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) pathPos, uint laneID, [VehicleType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.VehicleType) laneVehicleType, ref [Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) target)

###### protected bool ChangeVehicleType(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) pathPos, uint laneID)

###### protected void InvalidPath(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, ushort leaderID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) leaderData)

###### protected float CalculateTargetSpeed(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, float speedLimit, float curve)

###### protected void CalculateSegmentPosition(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) nextPosition, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) position, uint laneID, byte offset, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) prevPos, uint prevLaneID, byte prevOffset, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) dir, out float maxSpeed)

###### protected void CalculateSegmentPosition(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) position, uint laneID, byte offset, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) dir, out float maxSpeed)

###### protected bool StartPathFind(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### protected bool StartPathFind(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startPos, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endPos)

###### public bool CanLeave(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### public bool CanSpawnAt([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos)

###### protected bool ParkVehicle(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) pathPos, uint nextPath, int nextPositionIndex, out byte segmentOffset)

###### public void UpdateParkedVehicle(ushort parkedID, ref [VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked) parkedData)

###### public bool TrySpawn(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### public int GetTicketPrice(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### public [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) GetOwnerID(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### public [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) GetTargetID(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### protected bool IgnoreBlocked(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

