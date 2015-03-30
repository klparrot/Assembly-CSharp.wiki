# [TaxiwayAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/TaxiwayAI)
**Base Class**: [PlayerNetAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/PlayerNetAI)  

## Methods
###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data, [InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data, [InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public void GetEffectRadius(out float radius, out bool capped, out [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color)

###### public void CreateSegment(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data)

###### public float GetLengthSnap()

###### public float GetNodeInfoPriority(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data)

###### public bool DisplayTempSegment()

###### public void UpdateNodeFlags(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public void SimulationStep(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public void UpdateLanes(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data, bool loading)

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) GetGroupVertexColor([NetInfo.Segment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Segment) segmentInfo, int vertexIndex)

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) GetGroupVertexColor([NetInfo.Node](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Node) nodeInfo, int vertexIndex)

###### public bool IsInsideBuilding()

