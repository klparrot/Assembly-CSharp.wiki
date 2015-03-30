# [TrainTrackAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/TrainTrackAI)
**Base Class**: [TrainTrackBaseAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/TrainTrackBaseAI)  

## Fields
###### public [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) m_connectedInfo

###### public [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) m_connectedElevatedInfo

###### public [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) m_elevatedInfo

###### public [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) m_bridgeInfo

## Methods
###### public void GetEffectRadius(out float radius, out bool capped, out [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color)

###### public void CreateSegment(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data)

###### public float GetLengthSnap()

###### public void GetElevationLimits(out int min, out int max)

###### public [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) GetInfo(float elevation, float length, bool incoming, bool outgoing, bool curved, bool enableDouble, ref [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) errors)

###### public float GetNodeInfoPriority(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data)

###### public bool DisplayTempSegment()

###### public void UpdateNodeFlags(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) CheckBuildPosition(bool test, bool visualize, bool overlay, bool autofix, ref [NetTool.ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) startPoint, ref [NetTool.ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) middlePoint, ref [NetTool.ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) endPoint, out [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) ownerBuilding, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) ownerPosition, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) ownerDirection, out int productionRate)

###### public bool CanUpgradeTo([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info)

