# public class [BulldozeTool](https://github.com/cities-skylines/Assembly-CSharp/wiki/BulldozeTool)
**Base Class**: [DefaultTool](https://github.com/cities-skylines/Assembly-CSharp/wiki/DefaultTool)  

## Fields
###### private [Mode](https://github.com/cities-skylines/Assembly-CSharp/wiki/BulldozeTool.Mode) m_bulldozingMode

###### private [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) m_bulldozingService

###### private [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) m_lastInstance

###### private [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) m_lastInstance2

###### private float m_deleteTimer

###### private int m_refundAmount

###### public [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) m_lastNetInfo

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_lastStartPos

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_lastEndPos

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_lastStartDir

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_lastEndDir

## Methods
###### protected void Awake()

###### protected void OnToolGUI()

###### protected void OnEnable()

###### protected void OnDisable()

###### protected void OnToolUpdate()

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) GetSegmentPosition(ushort segment)

###### protected void OnToolLateUpdate()

###### private IEnumerator CancelBulldoze()

###### private IEnumerator DeleteNode(ushort node)

###### private void DeleteNodeImpl(ushort node)

###### private IEnumerator DeleteSegment(ushort segment, ushort segment2)

###### private void DeleteSegmentImpl(ushort segment)

###### private IEnumerator TryDeleteBuilding(ushort building)

###### private IEnumerator DeleteBuilding(ushort building)

###### private void DeleteBuildingImpl(ushort building)

###### private IEnumerator DeleteProp(ushort prop)

###### private void DeletePropImpl(ushort prop)

###### private IEnumerator DeleteTree(uint tree)

###### private void DeleteTreeImpl(uint tree)

###### private IEnumerator DeleteLine(ushort line)

###### private void DeleteLineImpl(ushort line)

###### public bool GetTerrainIgnore()

###### public [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode.Flags) GetNodeIgnoreFlags()

###### public [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment.Flags) GetSegmentIgnoreFlags()

###### public [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building.Flags) GetBuildingIgnoreFlags()

###### public [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeInstance.Flags) GetTreeIgnoreFlags()

###### public [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInstance.Flags) GetPropIgnoreFlags()

###### public [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Flags) GetVehicleIgnoreFlags()

###### public [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked.Flags) GetParkedVehicleIgnoreFlags()

###### public [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance.Flags) GetCitizenIgnoreFlags()

###### public [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportLine.Flags) GetTransportIgnoreFlags()

###### public [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/District.Flags) GetDistrictIgnoreFlags()

###### public void SimulationStep()

###### private int GetBuildingRefundAmount(ushort building)

###### private int GetSegmentRefundAmount(ushort segment)

###### protected bool CheckBuilding(ushort building, ref [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) errors)

