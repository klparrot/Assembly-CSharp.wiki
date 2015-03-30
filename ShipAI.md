# [ShipAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/ShipAI)
**Base Class**: [VehicleAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleAI)  

## Fields
###### public [TransportInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportInfo) m_transportInfo

###### private [RenderGroup.MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) m_underwaterMeshData

## Methods
###### public [UnityEngine.Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) CalculateBodyMatrix([Vehicle.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Flags) flags, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, ref [UnityEngine.Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) rotation, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) scale, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) swayPosition)

###### public [UnityEngine.Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) CalculateTyreMatrix([Vehicle.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Flags) flags, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, ref [UnityEngine.Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) rotation, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) scale, ref [UnityEngine.Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) bodyMatrix)

###### public [RenderGroup.MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) GetEffectMeshData()

###### public void CreateVehicle(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### public void SimulationStep(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) physicsLodRefPos)

###### public void SimulationStep(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, ref [Vehicle.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) frameData, ushort leaderID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) leaderData, int lodPhysics)

###### public void FrameDataUpdated(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, ref [Vehicle.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) frameData)

###### private void ReserveSpace(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, ref [Vehicle.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) frameData, bool moving)

###### private void CheckOtherVehicles(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, ref [Vehicle.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) frameData, ref float maxSpeed, ref bool blocked, float maxDistance, float maxBraking, int lodPhysics)

###### private ushort CheckOtherVehicle(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, ref [Vehicle.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) frameData, ref float maxSpeed, ref bool blocked, float maxBraking, ushort otherID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) otherData, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max, int lodPhysics)

###### public bool CanSpawnAt([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos)

###### private static bool CheckOverlap([ColossalFramework.Math.Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) segment, ushort ignoreVehicle)

###### private static ushort CheckOverlap([ColossalFramework.Math.Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) segment, ushort ignoreVehicle, ushort otherID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) otherData, ref bool overlap)

###### protected void UpdatePathTargetPositions(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) refPos, ushort leaderID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) leaderData, ref int index, float minSqrDistanceA, float minSqrDistanceB, float minSqrDistanceC)

###### private static float CalculateMaxSpeed(float targetDistance, float targetSpeed, float maxBraking)

###### protected void CalculateSegmentPosition(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [PathUnit.Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) nextPosition, [PathUnit.Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) position, uint laneID, byte offset, [PathUnit.Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) prevPos, uint prevLaneID, byte prevOffset, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) dir, out float maxSpeed)

###### protected void CalculateSegmentPosition(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [PathUnit.Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) position, uint laneID, byte offset, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) dir, out float maxSpeed)

###### protected bool StartPathFind(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startPos, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endPos)

###### protected bool StartPathFind(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startPos, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endPos, bool startBothWays, bool endBothWays)

###### public bool TrySpawn(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

