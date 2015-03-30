# [BulldozeTool](https://github.com/cities-skylines/Assembly-CSharp/wiki/BulldozeTool)
**Base Class**: [DefaultTool](https://github.com/cities-skylines/Assembly-CSharp/wiki/DefaultTool)  

## Fields
###### private [BulldozeTool.Mode](https://github.com/cities-skylines/Assembly-CSharp/wiki/BulldozeTool.Mode) m_bulldozingMode

###### private [ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) m_bulldozingService

###### private [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) m_lastInstance

###### private [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) m_lastInstance2

###### private float m_deleteTimer

###### private int m_refundAmount

###### public [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) m_lastNetInfo

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_lastStartPos

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_lastEndPos

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_lastStartDir

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_lastEndDir

## Methods
###### protected void Awake()

###### protected void OnToolGUI()

###### protected void OnEnable()

###### protected void OnDisable()

###### protected void OnToolUpdate()

###### private [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) GetSegmentPosition(ushort segment)

###### protected void OnToolLateUpdate()

###### private System.Collections.IEnumerator CancelBulldoze()

###### private System.Collections.IEnumerator DeleteNode(ushort node)

###### private void DeleteNodeImpl(ushort node)

###### private System.Collections.IEnumerator DeleteSegment(ushort segment, ushort segment2)

###### private void DeleteSegmentImpl(ushort segment)

###### private System.Collections.IEnumerator TryDeleteBuilding(ushort building)

###### private System.Collections.IEnumerator DeleteBuilding(ushort building)

###### private void DeleteBuildingImpl(ushort building)

###### private System.Collections.IEnumerator DeleteProp(ushort prop)

###### private void DeletePropImpl(ushort prop)

###### private System.Collections.IEnumerator DeleteTree(uint tree)

###### private void DeleteTreeImpl(uint tree)

###### private System.Collections.IEnumerator DeleteLine(ushort line)

###### private void DeleteLineImpl(ushort line)

###### public bool GetTerrainIgnore()

###### public [NetNode.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode.Flags) GetNodeIgnoreFlags()

###### public [NetSegment.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment.Flags) GetSegmentIgnoreFlags()

###### public [Building.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building.Flags) GetBuildingIgnoreFlags()

###### public [TreeInstance.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeInstance.Flags) GetTreeIgnoreFlags()

###### public [PropInstance.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInstance.Flags) GetPropIgnoreFlags()

###### public [Vehicle.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Flags) GetVehicleIgnoreFlags()

###### public [VehicleParked.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked.Flags) GetParkedVehicleIgnoreFlags()

###### public [CitizenInstance.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance.Flags) GetCitizenIgnoreFlags()

###### public [TransportLine.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportLine.Flags) GetTransportIgnoreFlags()

###### public [District.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/District.Flags) GetDistrictIgnoreFlags()

###### public void SimulationStep()

###### private int GetBuildingRefundAmount(ushort building)

###### private int GetSegmentRefundAmount(ushort segment)

###### protected bool CheckBuilding(ushort building, ref [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) errors)

