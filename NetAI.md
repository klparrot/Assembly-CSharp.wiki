# [NetAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetAI)
**Base Class**: [PrefabAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabAI)  

## Fields
###### public [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) m_info

## Methods
###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data, [InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data, [InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public bool ColorizeProps([InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public void GetEffectRadius(out float radius, out bool capped, out [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color)

###### public string GetConstructionInfo(int productionRate)

###### public void GetNodeState(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) nodeData, ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) segmentData, out [NetNode.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode.Flags) flags, out [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color)

###### public void InitializePrefab()

###### public void DestroyPrefab()

###### public void GetPlacementInfoMode(out [InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) mode, out [InfoManager.SubInfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.SubInfoMode) subMode)

###### public void CreateSegment(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data)

###### public void ReleaseSegment(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data)

###### public void SegmentLoaded(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data)

###### public void SimulationStep(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data)

###### public void CreateNode(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public void ReleaseNode(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public void NodeLoaded(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public void ManualActivation(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data, [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) oldInfo)

###### public void ManualDeactivation(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data)

###### public void GetNoiseAccumulation(out int noiseAccumulation, out float noiseRadius)

###### public void GetTransportAccumulation(out int publicTransportAccumulation, out float publicTransportRadius)

###### public void TrafficDirectionUpdated(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public void AfterTerrainUpdate(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public void SimulationStep(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public void GetNodeBuilding(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data, out [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) building, out float heightOffset)

###### public float GetLengthSnap()

###### public void GetElevationLimits(out int min, out int max)

###### public [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) GetInfo(float elevation, float length, bool incoming, bool outgoing, bool curved, bool enableDouble, ref [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) errors)

###### public float GetNodeInfoPriority(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data)

###### public bool RequireDoubleSegments()

###### public bool CanModify()

###### public bool WantTrafficLights()

###### public void UpdateNode(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public int GetConstructionCost([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startPos, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endPos, float startHeight, float endHeight)

###### public int GetMaintenanceCost([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startPos, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endPos)

###### public bool IsUnderground()

###### public bool IsInsideBuilding()

###### public bool BuildUnderground()

###### public bool BuildOnWater()

###### public bool DisplayTempSegment()

###### public void NearbyLanesUpdated(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public void UpdateLaneConnection(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public void UpdateLanes(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data, bool loading)

###### public void UpdateSegmentFlags(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data)

###### public void UpdateNodeFlags(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public float MaxTransportWaitDistance()

###### public [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) CheckBuildPosition(bool test, bool visualize, bool overlay, bool autofix, ref [NetTool.ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) startPoint, ref [NetTool.ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) middlePoint, ref [NetTool.ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) endPoint, out [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) ownerBuilding, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) ownerPosition, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) ownerDirection, out int productionRate)

###### private static bool ForceValidDirection([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction, ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) node)

###### private static bool ForceValidDirection([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction, ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) segment)

###### public void ConnectionSucceeded(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### public void UpgradeFailed()

###### public void UpgradeSucceeded()

###### public void UpdateGuide([GuideController](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideController) guideController)

###### public bool CanUpgradeTo([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info)

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) GetGroupVertexColor([NetInfo.Segment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Segment) segmentInfo, int vertexIndex)

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) GetGroupVertexColor([NetInfo.Node](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Node) nodeInfo, int vertexIndex)

###### public int GetConstructionCost()

###### public int GetMaintenanceCost()

###### public string GetLocalizedTooltip()

###### public bool WorksAsNet()

###### public float GetTerrainLowerOffset()

###### public bool FlattenGroundNodes()

