# [VehicleAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleAI)
**Base Class**: [PrefabAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabAI)  

## Fields
###### public [VehicleInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo) m_info

## Methods
###### public void InitializeAI()

###### public void ReleaseAI()

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, [InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort parkedVehicleID, ref [VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked) data, [InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public [UnityEngine.Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) CalculateBodyMatrix([Vehicle.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Flags) flags, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, ref [UnityEngine.Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) rotation, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) scale, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) swayPosition)

###### public [UnityEngine.Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) CalculateBodyMatrix([VehicleParked.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked.Flags) flags, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, ref [UnityEngine.Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) rotation)

###### public [UnityEngine.Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) CalculateTyreMatrix([Vehicle.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Flags) flags, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, ref [UnityEngine.Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) rotation, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) scale, ref [UnityEngine.Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) bodyMatrix)

###### public [UnityEngine.Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) CalculateTyreMatrix([VehicleParked.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked.Flags) flags, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, ref [UnityEngine.Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) rotation, ref [UnityEngine.Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) bodyMatrix)

###### public string GetLocalizedStatus(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, out [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) target)

###### public string GetLocalizedStatus(ushort parkedVehicleID, ref [VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked) data, out [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) target)

###### public void GetBufferStatus(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, out string localeKey, out int current, out int max)

###### public bool GetProgressStatus(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, out float current, out float max)

###### public [RenderGroup.MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) GetEffectMeshData()

###### public void CreateVehicle(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### public void ReleaseVehicle(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### public void SimulationStep(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) physicsLodRefPos)

###### public void SimulationStep(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, ushort leaderID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) leaderData, int lodPhysics)

###### public void FrameDataUpdated(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, ref [Vehicle.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) frameData)

###### public void SimulationStep(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, ref [Vehicle.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) frameData, ushort leaderID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) leaderData, int lodPhysics)

###### public void LoadVehicle(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### public void SetSource(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, ushort sourceBuilding)

###### public void SetTarget(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, ushort targetBuilding)

###### public void BuildingRelocated(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, ushort building)

###### public void SetTransportLine(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, ushort transportLine)

###### public void StartTransfer(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, [TransferManager.TransferReason](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferReason) material, [TransferManager.TransferOffer](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferOffer) offer)

###### public void GetSize(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, out int size, out int max)

###### protected void UpdatePathTargetPositions(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) refPos, ref int index, int max, float minSqrDistanceA, float minSqrDistanceB)

###### protected void UpdateNodeTargetPos(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) nodeData, ref [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) targetPos, int index)

###### public void UpdateBuildingTargetPositions(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) refPos, ushort leaderID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) leaderData, ref int index, float minSqrDistance)

###### public bool ArriveAtDestination(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### protected void ArrivingToDestination(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### protected bool NeedChangeVehicleType(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [PathUnit.Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) pathPos, uint laneID, [VehicleInfo.VehicleType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.VehicleType) laneVehicleType, ref [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) target)

###### protected bool ChangeVehicleType(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [PathUnit.Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) pathPos, uint laneID)

###### protected void InvalidPath(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, ushort leaderID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) leaderData)

###### protected float CalculateTargetSpeed(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, float speedLimit, float curve)

###### protected void CalculateSegmentPosition(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [PathUnit.Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) nextPosition, [PathUnit.Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) position, uint laneID, byte offset, [PathUnit.Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) prevPos, uint prevLaneID, byte prevOffset, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) dir, out float maxSpeed)

###### protected void CalculateSegmentPosition(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [PathUnit.Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) position, uint laneID, byte offset, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) dir, out float maxSpeed)

###### protected bool StartPathFind(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### protected bool StartPathFind(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startPos, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endPos)

###### public bool CanLeave(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### public bool CanSpawnAt([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos)

###### protected bool ParkVehicle(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [PathUnit.Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) pathPos, uint nextPath, int nextPositionIndex, out byte segmentOffset)

###### public void UpdateParkedVehicle(ushort parkedID, ref [VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked) parkedData)

###### public bool TrySpawn(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### public int GetTicketPrice(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### public [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) GetOwnerID(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### public [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) GetTargetID(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### protected bool IgnoreBlocked(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

