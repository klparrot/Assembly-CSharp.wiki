# [CargoTruckAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/CargoTruckAI)
**Base Class**: [CarAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/CarAI)  

## Fields
###### public int m_cargoCapacity

###### public bool m_isHeavyVehicle

## Methods
###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, [InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public string GetLocalizedStatus(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, out [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) target)

###### public void GetBufferStatus(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, out string localeKey, out int current, out int max)

###### public void CreateVehicle(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### public void ReleaseVehicle(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### public void SimulationStep(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) physicsLodRefPos)

###### protected void PathfindSuccess(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### protected void PathfindFailure(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### public void LoadVehicle(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### public void SetSource(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, ushort sourceBuilding)

###### public void SetTarget(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, ushort targetBuilding)

###### public void BuildingRelocated(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, ushort building)

###### public void StartTransfer(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, [TransferManager.TransferReason](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferReason) material, [TransferManager.TransferOffer](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferOffer) offer)

###### public void GetSize(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, out int size, out int max)

###### private void RemoveOffers(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### private void RemoveSource(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### private void RemoveTarget(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### private bool ArriveAtTarget(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### private bool ArriveAtSource(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### public bool ArriveAtDestination(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### public void UpdateBuildingTargetPositions(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) refPos, ushort leaderID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) leaderData, ref int index, float minSqrDistance)

###### protected bool NeedChangeVehicleType(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [PathUnit.Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) pathPos, uint laneID, [VehicleInfo.VehicleType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.VehicleType) laneVehicleType, ref [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) targetPos)

###### protected bool ChangeVehicleType(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [PathUnit.Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) pathPos, uint laneID)

###### public static ushort FindNextCargoParent(ushort sourceBuilding, [ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService)

###### public static void SwitchCargoParent(ushort source, ushort target)

###### private static ushort FindCargoParent(ushort sourceBuilding, ushort targetBuilding, [ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService)

###### private static bool SkipNonCarPaths(ref uint path, ref byte pathPositionIndex, ref byte lastPathOffset, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) lastPos)

###### protected bool StartPathFind(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### protected bool StartPathFind(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startPos, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endPos, bool startBothWays, bool endBothWays)

###### public [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) GetTargetID(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### protected bool IsHeavyVehicle()

