# public class [HumanAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/HumanAI)
**Base Class**: [CitizenAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenAI)  

## Methods
###### public Color GetColor(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data, [InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### protected [TransferReason](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferReason) GetLeavingReason(uint citizenID, ref [Citizen](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen) data)

###### protected void FindVisitPlace(uint citizenID, ushort sourceBuilding, [TransferReason](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferReason) reason)

###### protected bool StartMoving(uint citizenID, ref [Citizen](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen) data, ushort sourceBuilding, ushort targetBuilding)

###### public void SimulationStep(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data, Vector3 physicsLodRefPos)

###### protected void PathfindSuccess(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data)

###### protected void PathfindFailure(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data)

###### protected void Spawn(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data)

###### public void SimulationStep(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, ref [Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance.Frame) frameData, bool lodPhysics)

###### protected bool CheckSegmentChange(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) prevPos, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) nextPos, int prevOffset, int nextOffset, [Bezier3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Bezier3) bezier)

###### protected bool CheckLaneChange(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) prevPos, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) nextPos, int prevOffset, int nextOffset)

###### private bool CheckTrafficLights(ushort node, ushort segment)

###### protected bool EnterVehicle(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData)

###### public bool TransportArriveAtSource(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, Vector3 currentPos, Vector3 nextTarget)

###### public bool TransportArriveAtTarget(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, Vector3 currentPos, Vector3 nextTarget, ref [TransportPassengerData](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportPassengerData) passengerData, bool forceUnload)

###### public bool SetCurrentVehicle(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, ushort vehicleID, uint unitID, Vector3 position)

###### private bool GetNextTargetPosition(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, Vector3 refPos, out Vector3 pos)

###### private Vector4 GetTransportWaitPosition(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, ref [Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance.Frame) frameData, float minSqrDistance)

###### protected Vector4 GetVehicleEnterPosition(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, float minSqrDistance)

###### protected void GetBuildingTargetPosition(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, float minSqrDistance)

###### protected bool ArriveAtTarget(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData)

###### protected void ArriveAtDestination(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, bool success)

###### protected [VehicleInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo) GetVehicleInfo(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, bool forceProbability)

