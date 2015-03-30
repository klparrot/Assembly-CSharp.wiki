# [DefaultTool](https://github.com/cities-skylines/Assembly-CSharp/wiki/DefaultTool)
**Base Class**: [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase)  

## Fields
###### public [ColossalFramework.CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_cursor

###### protected [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_mousePosition

###### protected [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) m_hoverInstance

###### protected [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) m_hoverInstance2

###### protected [UnityEngine.Ray](http://docs.unity3d.com/ScriptReference/Ray.html) m_mouseRay

###### protected float m_mouseRayLength

###### protected [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_rayRight

###### protected bool m_mouseRayValid

###### protected [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) m_selectErrors

###### private int m_freneticPlayer

###### private static System.Action <>f__am$cacheA

## Methods
###### protected void Awake()

###### protected void OnDestroy()

###### protected void OnToolGUI()

###### protected void OnEnable()

###### protected void OnDisable()

###### public void RenderOverlay([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void OnToolUpdate()

###### protected void OnToolLateUpdate()

###### public void ChangeTarget([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) oldID, [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) newID)

###### private System.Collections.IEnumerator DisableTool()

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

###### public [ToolBase.RaycastService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.RaycastService) GetService()

###### public void SimulationStep()

###### private ushort FindSecondarySegment(ushort segment)

###### protected bool CheckNode(ushort node, ref [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) errors)

###### protected bool CheckSegment(ushort segment, ref [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) errors)

###### protected bool CheckBuilding(ushort building, ref [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) errors)

###### protected bool CheckProp(ushort prop, ref [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) errors)

###### protected bool CheckTree(uint tree, ref [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) errors)

###### protected bool CheckVehicle(ushort vehicle, ref [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) errors)

###### protected bool CheckParkedVehicle(ushort parkedVehicle, ref [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) errors)

###### protected bool CheckCitizen(ushort citizenInstance, ref [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) errors)

###### private void SetHoverInstance([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id)

###### private void SetHoverInstance2([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id)

###### public [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) GetErrors()

###### public static void OpenWorldInfoPanel([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position)

###### private static bool IsCityService([ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service)

###### private static bool IsTransportService([ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service)

###### private static void <OnToolGUI>m__146()

