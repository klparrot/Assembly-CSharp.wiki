# public class [CitizenAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenAI)
**Base Class**: [PrefabAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabAI)  

## Fields
###### public [CitizenInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInfo) m_info

## Methods
###### public void InitializeAI()

###### public void ReleaseAI()

###### public Color GetColor(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data, [InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public void SetRenderParameters([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data, Vector3 position, Quaternion rotation, Vector3 velocity, Color color, bool underground)

###### public string GetLocalizedStatus(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data, out [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) target)

###### public string GetLocalizedStatus(uint citizenID, ref [Citizen](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen) data, out [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) target)

###### public void SimulationStep(uint citizenID, ref [Citizen](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen) data)

###### public void SimulationStep(uint homeID, ref [CitizenUnit](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenUnit) data)

###### public void StartTransfer(uint citizenID, ref [Citizen](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen) data, [TransferReason](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferReason) material, [TransferOffer](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferOffer) offer)

###### public void CreateInstance(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data)

###### public void ReleaseInstance(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data)

###### public void SimulationStep(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data, Vector3 physicsLodRefPos)

###### public void SimulationStep(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, ref [Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance.Frame) frameData, bool lodPhysics)

###### public void LoadInstance(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data)

###### public void SetSource(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data, ushort sourceBuilding)

###### public void SetTarget(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data, ushort targetBuilding)

###### public void JoinTarget(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data, ushort otherInstance)

###### public void BuildingRelocated(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data, ushort building)

###### public bool TransportArriveAtSource(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, Vector3 currentPos, Vector3 nextTarget)

###### public bool TransportArriveAtTarget(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, Vector3 currentPos, Vector3 nextTarget, ref [TransportPassengerData](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportPassengerData) passengerData, bool forceUnload)

###### public bool SetCurrentVehicle(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, ushort vehicleID, uint unitID, Vector3 position)

###### protected Vector4 GetPathTargetPosition(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, ref [Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance.Frame) frameData, float minSqrDistance)

###### protected bool CheckSegmentChange(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) prevPos, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) nextPos, int prevOffset, int nextOffset, [Bezier3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Bezier3) bezier)

###### protected bool CheckLaneChange(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) prevPos, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) nextPos, int prevOffset, int nextOffset)

###### protected bool SpawnVehicle(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) pathPos)

###### protected void CheckCollisions(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, Vector3 sourcePos, Vector3 targetPos, ushort buildingID, ref Vector3 pushAmount, ref float pushDivider)

###### private ushort CheckCollisions(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, [Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) segment, Vector3 min, Vector3 max, ushort otherID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) otherData, ref Vector3 pushAmount, ref float pushDivider)

###### private ushort CheckCollisions(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, [Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) segment, Vector3 min, Vector3 max, ushort otherID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) otherData, ref Vector3 pushAmount, ref float pushDivider)

###### private ushort CheckCollisions(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, [Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) segment, Vector3 min, Vector3 max, ushort otherID, ref [VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked) otherData, ref Vector3 pushAmount, ref float pushDivider)

###### protected void InvalidPath(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData)

###### protected bool StartPathFind(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData)

###### protected bool StartPathFind(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, Vector3 startPos, Vector3 endPos, [VehicleInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo) vehicleInfo)

###### public bool FindPathPosition(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, Vector3 pos, [LaneType](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.LaneType) laneTypes, [VehicleType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.VehicleType) vehicleTypes, out [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) position)

###### public bool IsAnimal()

###### public string GenerateName(ushort instanceID)

