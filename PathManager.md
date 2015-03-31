# public class [PathManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathManager)
**Base Class**: [SimulationManagerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManagerBase`2)\<[PathManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathManager), [PathProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathProperties)\>  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### public int m_pathUnitCount

###### public int m_renderPathGizmo

###### public [Array32](https://github.com/cities-skylines/Assembly-CSharp/wiki/Array32`1)\<[PathUnit](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit)\> m_pathUnits

###### public object m_bufferLock

###### private [PathFind[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathFind) m_pathfinds

###### private bool m_terminated

###### public const int MAX_PATHUNIT_COUNT = 262144

## Methods
###### protected void Awake()

###### private void OnDestroy()

###### private void OnDrawGizmosSelected()

###### public static bool FindPathPosition([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [LaneType](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.LaneType) laneType, [VehicleType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.VehicleType) vehicleType, float maxDistance, out [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) pathPos)

###### public static bool FindPathPosition([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [LaneType](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.LaneType) laneType, [VehicleType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.VehicleType) vehicleType, float maxDistance, out [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) pathPosA, out [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) pathPosB, out float distanceSqrA, out float distanceSqrB)

###### public static [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) CalculatePosition([Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) pathPos)

###### public static uint GetLaneID([Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) pathPos)

###### public bool CreatePath(out uint unit, ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) randomizer, uint buildIndex, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) startPos, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) endPos, [LaneType](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.LaneType) laneTypes, [VehicleType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.VehicleType) vehicleTypes, float maxLength)

###### public bool CreatePath(out uint unit, ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) randomizer, uint buildIndex, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) startPosA, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) startPosB, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) endPosA, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) endPosB, [LaneType](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.LaneType) laneTypes, [VehicleType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.VehicleType) vehicleTypes, float maxLength)

###### public bool CreatePath(out uint unit, ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) randomizer, uint buildIndex, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) startPosA, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) startPosB, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) endPosA, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) endPosB, [LaneType](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.LaneType) laneTypes, [VehicleType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.VehicleType) vehicleTypes, float maxLength, bool isHeavyVehicle, bool ignoreBlocked, bool stablePath, bool skipQueue)

###### public bool CreatePath(out uint unit, ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) randomizer, uint buildIndex, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) startPosA, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) startPosB, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) endPosA, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) endPosB, [Position](https://github.com/cities-skylines/Assembly-CSharp/wiki/PathUnit.Position) vehiclePosition, [LaneType](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.LaneType) laneTypes, [VehicleType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.VehicleType) vehicleTypes, float maxLength, bool isHeavyVehicle, bool ignoreBlocked, bool stablePath, bool skipQueue)

###### public void WaitForAllPaths()

###### public bool AddPathReference(uint unit)

###### public void ReleaseFirstUnit(ref uint unit)

###### public void ReleasePath(uint unit)

###### protected void SimulationStepImpl(int subStep)

###### public void GetData([FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)\> data)

###### string ISimulationManager.GetName()

###### [ThreadProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadProfiler) ISimulationManager.GetSimulationProfiler()

###### void ISimulationManager.SimulationStep(int subStep)

