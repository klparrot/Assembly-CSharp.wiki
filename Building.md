# [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building)
**Base Class**: System.ValueType  

## Fields
###### public [Building.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building.Frame) m_frame0

###### public [Building.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building.Frame) m_frame1

###### public [Building.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building.Frame) m_frame2

###### public [Building.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building.Frame) m_frame3

###### public [Building.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building.Flags) m_flags

###### public [Notification.Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) m_problems

###### public uint m_buildIndex

###### public uint m_citizenUnits

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_position

###### public float m_angle

###### public ushort m_netNode

###### public ushort m_waterSource

###### public ushort m_nextGridBuilding

###### public ushort m_nextGridBuilding2

###### public ushort m_ownVehicles

###### public ushort m_guestVehicles

###### public ushort m_sourceCitizens

###### public ushort m_targetCitizens

###### public ushort m_electricityBuffer

###### public ushort m_waterBuffer

###### public ushort m_sewageBuffer

###### public ushort m_garbageBuffer

###### public ushort m_crimeBuffer

###### public ushort m_customBuffer1

###### public ushort m_customBuffer2

###### public ushort m_infoIndex

###### public byte m_baseHeight

###### public byte m_productionRate

###### public byte m_waterPollution

###### public byte m_fireIntensity

###### public byte m_happiness

###### public byte m_health

###### public byte m_citizenCount

###### public byte m_lastFrame

###### public byte m_tempImport

###### public byte m_tempExport

###### public byte m_finalImport

###### public byte m_finalExport

###### public byte m_electricityProblemTimer

###### public byte m_waterProblemTimer

###### public byte m_workerProblemTimer

###### public byte m_incomingProblemTimer

###### public byte m_outgoingProblemTimer

###### public byte m_healthProblemTimer

###### public byte m_deathProblemTimer

###### public byte m_serviceProblemTimer

###### public byte m_taxProblemTimer

###### public byte m_majorProblemTimer

###### public byte m_levelUpProgress

###### public byte m_width

###### public byte m_length

###### public byte m_education1

###### public byte m_education2

###### public byte m_education3

###### public byte m_teens

###### public byte m_youngs

###### public byte m_adults

###### public byte m_seniors

###### public byte m_fireHazard

###### private static ushort[] TempMask

## Properties
###### public [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) Info { get; set; }

###### public int Width { get; set; }

###### public int Length { get; set; }

## Methods
###### public void RenderInstance([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ushort buildingID, int layerMask)

###### private void RenderInstance([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ushort buildingID, int layerMask, [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info, ref [RenderManager.Instance](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.Instance) data)

###### public static void RenderLod([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [BuildingInfoBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfoBase) info)

###### public void PlayAudio([AudioManager.ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo, ushort buildingID)

###### public [Building.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building.Frame) GetLastFrameData()

###### public [Building.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building.Frame) GetFrameData(uint simulationFrame)

###### public void SetFrameData(uint simulationFrame, [Building.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building.Frame) data)

###### public void GetInfoWidthLength(out [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info, out int width, out int length)

###### public static float CalculateLocalMeshOffset([BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info, int length)

###### public static [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) CalculateMeshPosition([BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float angle, int length)

###### public static [UnityEngine.Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) CalculateMeshRotation(float angle)

###### public void CalculateMeshPosition(out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) meshPosition, out [UnityEngine.Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) meshRotation)

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) CalculateSidewalkPosition()

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) CalculateSidewalkPosition(float xOffset, float zOffset)

###### public static [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) CalculateSidewalkPosition([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float angle, int length)

###### public static [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) CalculateSidewalkPosition([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float angle, int length, float xOffset, float zOffset)

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) CalculatePosition([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) offset)

###### public static [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) CalculatePosition([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float angle, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) offset)

###### private static void SampleHeight([BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, ref float minY, ref float maxY)

###### public static void SampleBuildingHeight([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos, float angle, int width, int length, [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info, out float minY, out float maxY, out float buildingY)

###### public void CalculateBuilding(ushort buildingID)

###### public void UpdateBuilding(ushort buildingID)

###### public void TerrainUpdated(ushort buildingID, float minX, float minZ, float maxX, float maxZ)

###### public void AfterTerrainUpdated(ushort buildingID, float minX, float minZ, float maxX, float maxZ)

###### public static void TerrainUpdated([BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info, ushort buildingID, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float angle, int width, int length, float minX, float minZ, float maxX, float maxZ)

###### public bool OverlapQuad(ushort buildingID, [ColossalFramework.Math.Quad2](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Quad2) quad, float minY, float maxY)

###### public bool RayCast([ColossalFramework.Math.Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) ray, out float t)

###### public void AddOwnVehicle(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### public void RemoveOwnVehicle(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### public void AddGuestVehicle(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### public void RemoveGuestVehicle(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### public void AddSourceCitizen(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data)

###### public void AddTargetCitizen(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data)

###### public void RemoveSourceCitizen(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data)

###### public void RemoveTargetCitizen(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data)

###### public uint GetEmptyCitizenUnit([CitizenUnit.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenUnit.Flags) flag)

###### public uint GetNotFullCitizenUnit([CitizenUnit.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenUnit.Flags) flag)

###### public uint FindCitizenUnit([CitizenUnit.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenUnit.Flags) flag, uint citizen)

###### public ushort FindSegment([ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Layer](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Layer) itemLayers)

###### public ushort FindNode([ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Layer](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Layer) itemLayers)

###### public bool ContainsSegment(ushort segment)

###### public bool ContainsNode(ushort node)

###### public ushort FindParentNode(ushort buildingID)

###### public bool CheckZoning([ItemClass.Zone](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Zone) zone)

###### private void CheckZoning([ItemClass.Zone](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Zone) zone, ref uint validCells, ref [ZoneBlock](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneBlock) block)

###### public float SampleWalkingHeight([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos, float terrainHeight)

###### public bool CalculateGroupData(ushort buildingID, int layer, ref int vertexCount, ref int triangleCount, ref int objectCount, ref [RenderGroup.VertexArrays](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.VertexArrays) vertexArrays)

###### public void PopulateGroupData(ushort buildingID, int groupX, int groupZ, int layer, ref int vertexIndex, ref int triangleIndex, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) groupPosition, [RenderGroup.MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) data, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max, ref float maxRenderDistance, ref float maxInstanceDistance)

