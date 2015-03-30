# [MonumentAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/MonumentAI)
**Base Class**: [PlayerBuildingAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/PlayerBuildingAI)  

## Fields
###### public int m_workPlaceCount0

###### public int m_workPlaceCount1

###### public int m_workPlaceCount2

###### public int m_workPlaceCount3

###### public int m_visitPlaceCount0

###### public int m_visitPlaceCount1

###### public int m_visitPlaceCount2

###### public int m_entertainmentAccumulation

###### public float m_entertainmentRadius

###### public int m_noiseAccumulation

###### public float m_noiseRadius

###### public int m_attractivenessAccumulation

###### public int m_monumentLevel

## Methods
###### public void GetImmaterialResourceRadius(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, out [ImmaterialResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resource1, out float radius1, out [ImmaterialResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resource2, out float radius2)

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, [InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public int GetResourceRate(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, [ImmaterialResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resource)

###### public void GetPlacementInfoMode(out [InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) mode, out [InfoManager.SubInfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.SubInfoMode) subMode)

###### public void CreateBuilding(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### public void BuildingLoaded(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, uint version)

###### public void ReleaseBuilding(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### public bool CheckUnlocking()

###### private bool CheckLevelUnlock()

###### protected void ManualActivation(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) buildingData)

###### protected void ManualDeactivation(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) buildingData)

###### public void BuildingDeactivated(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### protected void HandleWorkAndVisitPlaces(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) buildingData, ref [Citizen.BehaviourData](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.BehaviourData) behaviour, ref int aliveWorkerCount, ref int totalWorkerCount, ref int workPlaceCount, ref int aliveVisitorCount, ref int totalVisitorCount, ref int visitPlaceCount)

###### public void SimulationStep(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) buildingData, ref [Building.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building.Frame) frameData)

###### protected void ProduceGoods(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) buildingData, ref [Building.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building.Frame) frameData, int productionRate, ref [Citizen.BehaviourData](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.BehaviourData) behaviour, int aliveWorkerCount, int totalWorkerCount, int workPlaceCount, int aliveVisitorCount, int totalVisitorCount, int visitPlaceCount)

###### public [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) CheckBuildPosition(ushort relocateID, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, ref float angle, float waterHeight, ref [ColossalFramework.Math.Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) connectionSegment, out int productionRate, out int constructionCost)

###### public void GetPollutionAccumulation(out int ground, out int noise)

###### public bool CanBeBuilt()

###### public string GetLocalizedTooltip()

###### public string GetLocalizedStats(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

