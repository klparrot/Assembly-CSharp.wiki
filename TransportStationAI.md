# [TransportStationAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportStationAI)
**Base Class**: [DepotAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/DepotAI)  

## Fields
###### public [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) m_transportLineInfo

## Methods
###### public int GetPassengerCount(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### public void CreateBuilding(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### public void ReleaseBuilding(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### public void EndRelocating(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### protected void ManualActivation(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) buildingData)

###### protected void ManualDeactivation(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) buildingData)

###### private void ReleaseVehicles(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### private void CreateConnectionLines(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, ushort targetID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) target, int gateIndex)

###### private bool CreateConnectionNode(out ushort node, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position)

###### private bool CreateConnectionSegment(out ushort segment, ushort startNode, ushort endNode, int gateIndex)

###### public void BuildingDeactivated(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### protected void ProduceGoods(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) buildingData, ref [Building.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building.Frame) frameData, int productionRate, ref [Citizen.BehaviourData](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.BehaviourData) behaviour, int aliveWorkerCount, int totalWorkerCount, int workPlaceCount, int aliveVisitorCount, int totalVisitorCount, int visitPlaceCount)

###### private static void CalculateLanePassengers(uint firstLane, ref int passengerCount)

###### private static void CalculateLaneNodePassengers(ushort firstNode, ref int passengerCount)

###### private bool CreateOutgoingVehicle(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) buildingData, ushort startStop, int gateIndex)

###### private bool CreateIncomingVehicle(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) buildingData, ushort startStop, int gateIndex)

###### private ushort FindConnectionBuilding(ushort stop)

###### private ushort FindConnectionVehicle(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) buildingData, ushort targetStop, float maxDistance)

###### public [TransportInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportInfo) GetTransportLineInfo()

###### public string GetLocalizedStats(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

