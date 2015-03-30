# [RoadBaseAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/RoadBaseAI)
**Base Class**: [PlayerNetAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/PlayerNetAI)  

## Fields
###### public bool m_trafficLights

###### public bool m_highwayRules

###### public int m_noiseAccumulation

###### public float m_noiseRadius

###### public [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) m_outsideConnection

## Methods
###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data, [InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public bool ColorizeProps([InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data, [InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public void GetNodeState(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) nodeData, ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) segmentData, out [NetNode.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode.Flags) flags, out [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color)

###### public void CreateSegment(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data)

###### public void ReleaseSegment(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data)

###### public void NodeLoaded(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public void ManualActivation(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data, [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) oldInfo)

###### public void ManualDeactivation(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data)

###### public void GetNoiseAccumulation(out int noiseAccumulation, out float noiseRadius)

###### public void TrafficDirectionUpdated(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public void GetNodeBuilding(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data, out [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) building, out float heightOffset)

###### public bool WantTrafficLights()

###### public void UpdateNodeFlags(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public static void GetTrafficLightState(ushort nodeID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) segmentData, uint frame, out [RoadBaseAI.TrafficLightState](https://github.com/cities-skylines/Assembly-CSharp/wiki/RoadBaseAI.TrafficLightState) vehicleLightState, out [RoadBaseAI.TrafficLightState](https://github.com/cities-skylines/Assembly-CSharp/wiki/RoadBaseAI.TrafficLightState) pedestrianLightState)

###### public static void GetTrafficLightState(ushort nodeID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) segmentData, uint frame, out [RoadBaseAI.TrafficLightState](https://github.com/cities-skylines/Assembly-CSharp/wiki/RoadBaseAI.TrafficLightState) vehicleLightState, out [RoadBaseAI.TrafficLightState](https://github.com/cities-skylines/Assembly-CSharp/wiki/RoadBaseAI.TrafficLightState) pedestrianLightState, out bool vehicles, out bool pedestrians)

###### public static void SetTrafficLightState(ushort nodeID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) segmentData, uint frame, [RoadBaseAI.TrafficLightState](https://github.com/cities-skylines/Assembly-CSharp/wiki/RoadBaseAI.TrafficLightState) vehicleLightState, [RoadBaseAI.TrafficLightState](https://github.com/cities-skylines/Assembly-CSharp/wiki/RoadBaseAI.TrafficLightState) pedestrianLightState, bool vehicles, bool pedestrians)

###### public void SimulationStep(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data)

###### public void SimulationStep(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public void UpdateNode(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### private void UpdateOutsideFlags(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public void UpdateLanes(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data, bool loading)

###### public [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) CheckBuildPosition(bool test, bool visualize, bool overlay, bool autofix, ref [NetTool.ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) startPoint, ref [NetTool.ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) middlePoint, ref [NetTool.ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) endPoint, out [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) ownerBuilding, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) ownerPosition, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) ownerDirection, out int productionRate)

###### public bool CanUpgradeTo([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info)

###### public void UpgradeFailed()

###### public void UpgradeSucceeded()

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) GetGroupVertexColor([NetInfo.Segment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Segment) segmentInfo, int vertexIndex)

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) GetGroupVertexColor([NetInfo.Node](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Node) nodeInfo, int vertexIndex)

###### public string GetLocalizedTooltip()

