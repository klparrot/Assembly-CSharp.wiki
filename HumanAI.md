# [HumanAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/HumanAI)
**Base Class**: [CitizenAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenAI)  

## Methods
###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data, [InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### protected [TransferManager.TransferReason](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferReason) GetLeavingReason(uint citizenID, ref [Citizen](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen) data)

###### protected void FindVisitPlace(uint citizenID, ushort sourceBuilding, [TransferManager.TransferReason](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferReason) reason)

###### protected bool StartMoving(uint citizenID, ref [Citizen](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen) data, ushort sourceBuilding, ushort targetBuilding)

###### public void SimulationStep(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) physicsLodRefPos)

###### protected void PathfindSuccess(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data)

###### protected void PathfindFailure(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data)

###### protected void Spawn(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data)

###### public void SimulationStep(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, ref [CitizenInstance.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance.Frame) frameData, bool lodPhysics)

###### protected bool CheckSegmentChange(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, [PathUnit.Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) prevPos, [PathUnit.Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) nextPos, int prevOffset, int nextOffset, [ColossalFramework.Math.Bezier3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Bezier3) bezier)

###### protected bool CheckLaneChange(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, [PathUnit.Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) prevPos, [PathUnit.Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) nextPos, int prevOffset, int nextOffset)

###### private bool CheckTrafficLights(ushort node, ushort segment)

###### protected bool EnterVehicle(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData)

###### public bool TransportArriveAtSource(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) currentPos, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) nextTarget)

###### public bool TransportArriveAtTarget(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) currentPos, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) nextTarget, ref [TransportPassengerData](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportPassengerData) passengerData, bool forceUnload)

###### public bool SetCurrentVehicle(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, ushort vehicleID, uint unitID, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position)

###### private bool GetNextTargetPosition(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) refPos, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos)

###### private [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) GetTransportWaitPosition(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, ref [CitizenInstance.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance.Frame) frameData, float minSqrDistance)

###### protected [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) GetVehicleEnterPosition(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, float minSqrDistance)

###### protected void GetBuildingTargetPosition(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, float minSqrDistance)

###### protected bool ArriveAtTarget(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData)

###### protected void ArriveAtDestination(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, bool success)

###### protected [VehicleInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo) GetVehicleInfo(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, bool forceProbability)

