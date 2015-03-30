# [TrainAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/TrainAI)
**Base Class**: [VehicleAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleAI)  

## Fields
###### public [TransportInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportInfo) m_transportInfo

## Methods
###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, [InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public void SimulationStep(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) physicsLodRefPos)

###### public void SimulationStep(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, ref [Vehicle.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) frameData, ushort leaderID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) leaderData, int lodPhysics)

###### public void FrameDataUpdated(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, ref [Vehicle.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) frameData)

###### private void ForceTrafficLights(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, bool reserveSpace)

###### private static void ForceTrafficLights([PathUnit.Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) position)

###### protected void UpdatePathTargetPositions(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) refPos1, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) refPos2, ushort leaderID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) leaderData, ref int index, int max1, int max2, float minSqrDistanceA, float minSqrDistanceB)

###### private static bool CheckOverlap(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [ColossalFramework.Math.Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) segment, ushort ignoreVehicle)

###### private static ushort CheckOverlap(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [ColossalFramework.Math.Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) segment, ushort ignoreVehicle, ushort otherID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) otherData, ref bool overlap, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max)

###### protected float CalculateTargetSpeed(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, float speedLimit, float curve)

###### private void CheckNextLane(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, ref float maxSpeed, [PathUnit.Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) position, uint laneID, byte offset, [PathUnit.Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) prevPos, uint prevLaneID, byte prevOffset, [ColossalFramework.Math.Bezier3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Bezier3) bezier)

###### protected void CalculateSegmentPosition(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [PathUnit.Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) position, uint laneID, byte offset, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) dir, out float maxSpeed)

###### private static float GetMaxSpeed(ushort leaderID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) leaderData)

###### private static void Reverse(ushort leaderID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) leaderData)

###### private static void ResetTargets(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, ushort leaderID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) leaderData, bool pushPathPos)

###### private static void InitializePath(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### private static float CalculateMaxSpeed(float targetDistance, float targetSpeed, float maxBraking)

###### protected bool StartPathFind(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startPos, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endPos)

###### protected bool StartPathFind(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startPos, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endPos, bool startBothWays, bool endBothWays)

###### public bool TrySpawn(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

###### protected bool PathFindReady(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) vehicleData)

