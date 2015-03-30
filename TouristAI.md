# [TouristAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/TouristAI)
**Base Class**: [HumanAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/HumanAI)  

## Fields
###### public const int CAR_PROBABILITY = 20

## Methods
###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data, [InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public void SetRenderParameters([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [UnityEngine.Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) rotation, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color, bool underground)

###### public string GetLocalizedStatus(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data, out [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) target)

###### public string GetLocalizedStatus(uint citizenID, ref [Citizen](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen) data, out [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) target)

###### public void LoadInstance(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data)

###### public void SimulationStep(uint citizenID, ref [Citizen](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen) data)

###### public void StartTransfer(uint citizenID, ref [Citizen](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen) data, [TransferManager.TransferReason](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferReason) material, [TransferManager.TransferOffer](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferOffer) offer)

###### private bool DoRandomMove()

###### private [TransferManager.TransferReason](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferReason) GetShoppingReason()

###### private [TransferManager.TransferReason](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferReason) GetEntertainmentReason()

###### private void UpdateLocation(uint citizenID, ref [Citizen](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen) data)

###### public void SetSource(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data, ushort sourceBuilding)

###### public void SetTarget(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data, ushort targetBuilding)

###### public void BuildingRelocated(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data, ushort building)

###### private bool IsRoadConnection(ushort building)

###### protected bool SpawnVehicle(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, [PathUnit.Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) pathPos)

###### private bool TryJoinVehicle(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### protected bool StartPathFind(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData)

###### protected [VehicleInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo) GetVehicleInfo(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, bool forceProbability)

###### protected void ArriveAtDestination(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, bool success)

###### private void AddTouristVisit(uint citizenID, ushort buildingID)

