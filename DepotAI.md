# public class [DepotAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/DepotAI)
**Base Class**: [PlayerBuildingAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/PlayerBuildingAI)  

## Fields
###### public int m_workPlaceCount0

###### public int m_workPlaceCount1

###### public int m_workPlaceCount2

###### public int m_workPlaceCount3

###### public [TransportInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportInfo) m_transportInfo

###### public int m_noiseAccumulation

###### public float m_noiseRadius

###### public [SpawnPoint[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/DepotAI.SpawnPoint) m_spawnPoints

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_spawnPosition

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_spawnTarget

###### public bool m_canInvertTarget

## Methods
###### public void GetImmaterialResourceRadius(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, out [Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resource1, out float radius1, out [Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resource2, out float radius2)

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, [InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public int GetResourceRate(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, [Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resource)

###### public int GetVehicleCount(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### public void GetPlacementInfoMode(out [InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) mode, out [SubInfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.SubInfoMode) subMode)

###### public void CreateBuilding(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### public void BuildingLoaded(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, uint version)

###### public void ReleaseBuilding(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### protected void ManualActivation(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) buildingData)

###### protected void ManualDeactivation(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) buildingData)

###### public void StartTransfer(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, [TransferReason](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferReason) reason, [TransferOffer](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferOffer) offer)

###### public void BuildingDeactivated(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### protected void HandleWorkAndVisitPlaces(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) buildingData, ref [BehaviourData](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.BehaviourData) behaviour, ref int aliveWorkerCount, ref int totalWorkerCount, ref int workPlaceCount, ref int aliveVisitorCount, ref int totalVisitorCount, ref int visitPlaceCount)

###### protected void ProduceGoods(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) buildingData, ref [Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building.Frame) frameData, int productionRate, ref [BehaviourData](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.BehaviourData) behaviour, int aliveWorkerCount, int totalWorkerCount, int workPlaceCount, int aliveVisitorCount, int totalVisitorCount, int visitPlaceCount)

###### public void CalculateSpawnPosition(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) randomizer, [VehicleInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo) info, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) target)

###### public void CalculateUnspawnPosition(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) randomizer, [VehicleInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo) info, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) target)

###### public bool EnableNotUsedGuide()

###### public [TransportInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportInfo) GetTransportLineInfo()

###### public string GetLocalizedTooltip()

###### public string GetLocalizedStats(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### public void GetPollutionAccumulation(out int ground, out int noise)

