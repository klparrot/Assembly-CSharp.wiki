# [PlayerNetAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/PlayerNetAI)
**Base Class**: [NetAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetAI)  

## Fields
###### public int m_constructionCost

###### public int m_maintenanceCost

###### public [ManualMilestone](https://github.com/cities-skylines/Assembly-CSharp/wiki/ManualMilestone) m_createPassMilestone

## Methods
###### public void InitializePrefab()

###### public int GetConstructionCost([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startPos, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endPos, float startHeight, float endHeight)

###### public int GetMaintenanceCost([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startPos, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endPos)

###### public void CreateSegment(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data)

###### public void ReleaseSegment(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data)

###### public void SimulationStep(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data)

###### public void SimulationStep(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public int GetConstructionCost()

###### public int GetMaintenanceCost()

