# [WaterFacilityAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterFacilityAI)
**Base Class**: [PlayerBuildingAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/PlayerBuildingAI)  

## Fields
###### public int m_workPlaceCount0

###### public int m_workPlaceCount1

###### public int m_workPlaceCount2

###### public int m_workPlaceCount3

###### public int m_waterIntake

###### public int m_sewageOutlet

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_waterLocationOffset

###### public float m_maxWaterDistance

###### public bool m_useGroundWater

###### public int m_outletPollution

###### public int m_noiseAccumulation

###### public float m_noiseRadius

## Methods
###### public void GetNaturalResourceRadius(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, out [NaturalResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/NaturalResourceManager.Resource) resource1, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position1, out float radius1, out [NaturalResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/NaturalResourceManager.Resource) resource2, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position2, out float radius2)

###### public void GetImmaterialResourceRadius(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, out [ImmaterialResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resource1, out float radius1, out [ImmaterialResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resource2, out float radius2)

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, [InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public int GetResourceRate(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, [ImmaterialResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resource)

###### public int GetWaterRate(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### public static void GetWaterFacilityNumbers(out int activeIntakes, out int inactiveIntakes, out int activeOutlets, out int inactiveOutlets, out int activeTreatmentPlants, out int inactiveTreatmentPlants)

###### public void GetPlacementInfoMode(out [InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) mode, out [InfoManager.SubInfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.SubInfoMode) subMode)

###### public void CreateBuilding(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### public void ReleaseBuilding(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### protected void ManualActivation(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) buildingData)

###### protected void ManualDeactivation(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) buildingData)

###### public [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) CheckBuildPosition(ushort relocateID, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, ref float angle, float waterHeight, ref [ColossalFramework.Math.Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) connectionSegment, out int productionRate, out int constructionCost)

###### protected void HandleWorkAndVisitPlaces(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) buildingData, ref [Citizen.BehaviourData](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.BehaviourData) behaviour, ref int aliveWorkerCount, ref int totalWorkerCount, ref int workPlaceCount, ref int aliveVisitorCount, ref int totalVisitorCount, ref int visitPlaceCount)

###### protected void ProduceGoods(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) buildingData, ref [Building.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building.Frame) frameData, int productionRate, ref [Citizen.BehaviourData](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.BehaviourData) behaviour, int aliveWorkerCount, int totalWorkerCount, int workPlaceCount, int aliveVisitorCount, int totalVisitorCount, int visitPlaceCount)

###### protected bool CanSufferFromFlood()

###### private int HandleWaterSource(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, bool output, int rate, int max, float radius)

###### public void PlacementFailed()

###### public void PlacementSucceeded()

###### public void UpdateGuide([GuideController](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideController) guideController)

###### public void GetPollutionAccumulation(out int ground, out int noise)

###### public string GetLocalizedTooltip()

###### public string GetLocalizedStats(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

