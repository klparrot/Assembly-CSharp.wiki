# public class [PowerLineAI](https://github.com/klparrot/Assembly-CSharp/wiki/PowerLineAI)
**Base Class**: [PlayerNetAI](https://github.com/klparrot/Assembly-CSharp/wiki/PlayerNetAI)  

## Fields
###### public [BuildingInfo](https://github.com/klparrot/Assembly-CSharp/wiki/BuildingInfo) m_powerPoleInfo

###### public [EffectInfo](https://github.com/klparrot/Assembly-CSharp/wiki/EffectInfo) m_connectionEffect

## Methods
###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort segmentID, ref [NetSegment](https://github.com/klparrot/Assembly-CSharp/wiki/NetSegment) data, [InfoMode](https://github.com/klparrot/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort nodeID, ref [NetNode](https://github.com/klparrot/Assembly-CSharp/wiki/NetNode) data, [InfoMode](https://github.com/klparrot/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public void GetPlacementInfoMode(out [InfoMode](https://github.com/klparrot/Assembly-CSharp/wiki/InfoManager.InfoMode) mode, out [SubInfoMode](https://github.com/klparrot/Assembly-CSharp/wiki/InfoManager.SubInfoMode) subMode)

###### public void GetElevationLimits(out int min, out int max)

###### public void GetNodeBuilding(ushort nodeID, ref [NetNode](https://github.com/klparrot/Assembly-CSharp/wiki/NetNode) data, out [BuildingInfo](https://github.com/klparrot/Assembly-CSharp/wiki/BuildingInfo) building, out float heightOffset)

###### public void UpdateNode(ushort nodeID, ref [NetNode](https://github.com/klparrot/Assembly-CSharp/wiki/NetNode) data)

###### public void SimulationStep(ushort nodeID, ref [NetNode](https://github.com/klparrot/Assembly-CSharp/wiki/NetNode) data)

###### public void ConnectionSucceeded(ushort nodeID, ref [NetNode](https://github.com/klparrot/Assembly-CSharp/wiki/NetNode) data)

