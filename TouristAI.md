# public class [TouristAI](https://github.com/klparrot/Assembly-CSharp/wiki/TouristAI)
**Base Class**: [HumanAI](https://github.com/klparrot/Assembly-CSharp/wiki/HumanAI)  

## Fields
###### public const int CAR_PROBABILITY = 20

## Methods
###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort instanceID, ref [CitizenInstance](https://github.com/klparrot/Assembly-CSharp/wiki/CitizenInstance) data, [InfoMode](https://github.com/klparrot/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public void SetRenderParameters([CameraInfo](https://github.com/klparrot/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ushort instanceID, ref [CitizenInstance](https://github.com/klparrot/Assembly-CSharp/wiki/CitizenInstance) data, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) rotation, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, [Color](http://docs.unity3d.com/ScriptReference/Color.html) color, bool underground)

###### public string GetLocalizedStatus(ushort instanceID, ref [CitizenInstance](https://github.com/klparrot/Assembly-CSharp/wiki/CitizenInstance) data, out [InstanceID](https://github.com/klparrot/Assembly-CSharp/wiki/InstanceID) target)

###### public string GetLocalizedStatus(uint citizenID, ref [Citizen](https://github.com/klparrot/Assembly-CSharp/wiki/Citizen) data, out [InstanceID](https://github.com/klparrot/Assembly-CSharp/wiki/InstanceID) target)

###### public void LoadInstance(ushort instanceID, ref [CitizenInstance](https://github.com/klparrot/Assembly-CSharp/wiki/CitizenInstance) data)

###### public void SimulationStep(uint citizenID, ref [Citizen](https://github.com/klparrot/Assembly-CSharp/wiki/Citizen) data)

###### public void StartTransfer(uint citizenID, ref [Citizen](https://github.com/klparrot/Assembly-CSharp/wiki/Citizen) data, [TransferReason](https://github.com/klparrot/Assembly-CSharp/wiki/TransferManager.TransferReason) material, [TransferOffer](https://github.com/klparrot/Assembly-CSharp/wiki/TransferManager.TransferOffer) offer)

###### private bool DoRandomMove()

###### private [TransferReason](https://github.com/klparrot/Assembly-CSharp/wiki/TransferManager.TransferReason) GetShoppingReason()

###### private [TransferReason](https://github.com/klparrot/Assembly-CSharp/wiki/TransferManager.TransferReason) GetEntertainmentReason()

###### private void UpdateLocation(uint citizenID, ref [Citizen](https://github.com/klparrot/Assembly-CSharp/wiki/Citizen) data)

###### public void SetSource(ushort instanceID, ref [CitizenInstance](https://github.com/klparrot/Assembly-CSharp/wiki/CitizenInstance) data, ushort sourceBuilding)

###### public void SetTarget(ushort instanceID, ref [CitizenInstance](https://github.com/klparrot/Assembly-CSharp/wiki/CitizenInstance) data, ushort targetBuilding)

###### public void BuildingRelocated(ushort instanceID, ref [CitizenInstance](https://github.com/klparrot/Assembly-CSharp/wiki/CitizenInstance) data, ushort building)

###### private bool IsRoadConnection(ushort building)

###### protected bool SpawnVehicle(ushort instanceID, ref [CitizenInstance](https://github.com/klparrot/Assembly-CSharp/wiki/CitizenInstance) citizenData, [Position](https://github.com/klparrot/Assembly-CSharp/wiki/PathUnit.Position) pathPos)

###### private bool TryJoinVehicle(ushort instanceID, ref [CitizenInstance](https://github.com/klparrot/Assembly-CSharp/wiki/CitizenInstance) citizenData, ushort vehicleID, ref [Vehicle](https://github.com/klparrot/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### protected bool StartPathFind(ushort instanceID, ref [CitizenInstance](https://github.com/klparrot/Assembly-CSharp/wiki/CitizenInstance) citizenData)

###### protected [VehicleInfo](https://github.com/klparrot/Assembly-CSharp/wiki/VehicleInfo) GetVehicleInfo(ushort instanceID, ref [CitizenInstance](https://github.com/klparrot/Assembly-CSharp/wiki/CitizenInstance) citizenData, bool forceProbability)

###### protected void ArriveAtDestination(ushort instanceID, ref [CitizenInstance](https://github.com/klparrot/Assembly-CSharp/wiki/CitizenInstance) citizenData, bool success)

###### private void AddTouristVisit(uint citizenID, ushort buildingID)

