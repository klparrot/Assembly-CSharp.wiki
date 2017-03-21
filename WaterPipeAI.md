# public class [WaterPipeAI](https://github.com/klparrot/Assembly-CSharp/wiki/WaterPipeAI)
**Base Class**: [PlayerNetAI](https://github.com/klparrot/Assembly-CSharp/wiki/PlayerNetAI)  

## Fields
###### public [BuildingInfo](https://github.com/klparrot/Assembly-CSharp/wiki/BuildingInfo) m_junctionInfo

###### public [EffectInfo](https://github.com/klparrot/Assembly-CSharp/wiki/EffectInfo) m_connectionEffect

## Methods
###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort segmentID, ref [NetSegment](https://github.com/klparrot/Assembly-CSharp/wiki/NetSegment) data, [InfoMode](https://github.com/klparrot/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort nodeID, ref [NetNode](https://github.com/klparrot/Assembly-CSharp/wiki/NetNode) data, [InfoMode](https://github.com/klparrot/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public void GetEffectRadius(out float radius, out bool capped, out [Color](http://docs.unity3d.com/ScriptReference/Color.html) color)

###### public void GetPlacementInfoMode(out [InfoMode](https://github.com/klparrot/Assembly-CSharp/wiki/InfoManager.InfoMode) mode, out [SubInfoMode](https://github.com/klparrot/Assembly-CSharp/wiki/InfoManager.SubInfoMode) subMode)

###### public void GetNodeBuilding(ushort nodeID, ref [NetNode](https://github.com/klparrot/Assembly-CSharp/wiki/NetNode) data, out [BuildingInfo](https://github.com/klparrot/Assembly-CSharp/wiki/BuildingInfo) building, out float heightOffset)

###### public void UpdateNode(ushort nodeID, ref [NetNode](https://github.com/klparrot/Assembly-CSharp/wiki/NetNode) data)

###### public bool BuildUnderground()

###### public void ConnectionSucceeded(ushort nodeID, ref [NetNode](https://github.com/klparrot/Assembly-CSharp/wiki/NetNode) data)

###### public [Color32](http://docs.unity3d.com/ScriptReference/Color32.html) GetGroupVertexColor([Segment](https://github.com/klparrot/Assembly-CSharp/wiki/NetInfo.Segment) segmentInfo, int vertexIndex)

###### public [Color32](http://docs.unity3d.com/ScriptReference/Color32.html) GetGroupVertexColor([Node](https://github.com/klparrot/Assembly-CSharp/wiki/NetInfo.Node) nodeInfo, int vertexIndex)

