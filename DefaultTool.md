# public class [DefaultTool](https://github.com/cities-skylines/Assembly-CSharp/wiki/DefaultTool)
**Base Class**: [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase)  

## Fields
###### public [CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_cursor

###### protected [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_mousePosition

###### protected [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) m_hoverInstance

###### protected [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) m_hoverInstance2

###### protected [Ray](http://docs.unity3d.com/ScriptReference/Ray.html) m_mouseRay

###### protected float m_mouseRayLength

###### protected [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_rayRight

###### protected bool m_mouseRayValid

###### protected [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) m_selectErrors

###### private int m_freneticPlayer

## Methods
###### protected void Awake()

###### protected void OnDestroy()

###### protected void OnToolGUI()

###### protected void OnEnable()

###### protected void OnDisable()

###### public void RenderOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void OnToolUpdate()

###### protected void OnToolLateUpdate()

###### public void ChangeTarget([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) oldID, [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) newID)

###### private IEnumerator DisableTool()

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

###### public [RaycastService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.RaycastService) GetService()

###### public void SimulationStep()

###### private ushort FindSecondarySegment(ushort segment)

###### protected bool CheckNode(ushort node, ref [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) errors)

###### protected bool CheckSegment(ushort segment, ref [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) errors)

###### protected bool CheckBuilding(ushort building, ref [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) errors)

###### protected bool CheckProp(ushort prop, ref [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) errors)

###### protected bool CheckTree(uint tree, ref [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) errors)

###### protected bool CheckVehicle(ushort vehicle, ref [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) errors)

###### protected bool CheckParkedVehicle(ushort parkedVehicle, ref [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) errors)

###### protected bool CheckCitizen(ushort citizenInstance, ref [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) errors)

###### private void SetHoverInstance([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id)

###### private void SetHoverInstance2([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id)

###### public [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) GetErrors()

###### public static void OpenWorldInfoPanel([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position)

###### private static bool IsCityService([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service)

###### private static bool IsTransportService([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service)

