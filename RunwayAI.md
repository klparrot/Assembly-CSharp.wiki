# [RunwayAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/RunwayAI)
**Base Class**: [PlayerNetAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/PlayerNetAI)  

## Fields
###### public int m_noiseAccumulation

###### public float m_noiseRadius

## Methods
###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data, [InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data, [InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public void GetEffectRadius(out float radius, out bool capped, out [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color)

###### public void CreateSegment(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data)

###### public float GetLengthSnap()

###### public float GetNodeInfoPriority(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data)

###### public bool DisplayTempSegment()

###### public void UpdateNodeFlags(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public void GetNodeBuilding(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data, out [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) building, out float heightOffset)

###### public void SimulationStep(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data)

###### public void SimulationStep(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public void UpdateNode(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public void UpdateLaneConnection(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### private void AddLaneConnection(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data, uint laneID, byte offset)

###### private void RemoveLaneConnection(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) GetGroupVertexColor([NetInfo.Segment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Segment) segmentInfo, int vertexIndex)

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) GetGroupVertexColor([NetInfo.Node](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Node) nodeInfo, int vertexIndex)

