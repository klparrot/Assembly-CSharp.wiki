# [VehicleManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleManager)
**Base Class**: SimulationManagerBase<[VehicleManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleManager), [VehicleProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleProperties)>  
**Implements**: [IAudibleManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IAudibleManager)  
**Implements**: [IRenderableManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IRenderableManager)  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### public int m_vehicleCount

###### public int m_parkedCount

###### public int m_infoCount

###### public Array16<[Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle)> m_vehicles

###### public Array16<[VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked)> m_parkedVehicles

###### public ulong[] m_updatedParked

###### public bool m_parkedUpdated

###### public ushort[] m_vehicleGrid

###### public ushort[] m_vehicleGrid2

###### public ushort[] m_parkedGrid

###### public [UnityEngine.MaterialPropertyBlock](http://docs.unity3d.com/ScriptReference/MaterialPropertyBlock.html) m_materialBlock

###### public int ID_TyreMatrix

###### public int ID_TyrePosition

###### public int ID_LightState

###### public int ID_Color

###### public int ID_MainTex

###### public int ID_XYSMap

###### public int ID_ACIMap

###### public int[] ID_VehicleTransform

###### public int[] ID_VehicleLightState

###### public int[] ID_VehicleColor

###### public [AudioGroup](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioGroup) m_audioGroup

###### public [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_lodRgbAtlas

###### public [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_lodXysAtlas

###### public [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_lodAciAtlas

###### private ushort[] m_transferVehicles

###### private bool m_transferVehiclesDirty

###### private ulong[] m_renderBuffer

###### private ulong[] m_renderBuffer2

###### public const float VEHICLEGRID_CELL_SIZE = 32

###### public const int VEHICLEGRID_RESOLUTION = 540

###### public const float VEHICLEGRID_CELL_SIZE2 = 320

###### public const int VEHICLEGRID_RESOLUTION2 = 54

###### public const int MAX_VEHICLE_COUNT = 16384

###### public const int MAX_PARKED_COUNT = 32768

## Methods
###### private static int GetTransferIndex([ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

###### protected void Awake()

###### private void OnDestroy()

###### public void InitializeProperties([VehicleProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleProperties) properties)

###### public void DestroyProperties([VehicleProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleProperties) properties)

###### public void InitRenderData()

###### private System.Collections.IEnumerator InitRenderDataImpl()

###### protected void EndRenderingImpl([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void PlayAudioImpl([AudioManager.ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo)

###### public bool CreateVehicle(out ushort vehicle, ref [ColossalFramework.Math.Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) r, [VehicleInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo) info, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [TransferManager.TransferReason](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferReason) type, bool transferToSource, bool transferToTarget)

###### public void ReleaseVehicle(ushort vehicle)

###### private void ReleaseVehicleImplementation(ushort vehicle, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### public void AddToGrid(ushort vehicle, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, bool large)

###### public void AddToGrid(ushort vehicle, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, bool large, int gridX, int gridZ)

###### public void RemoveFromGrid(ushort vehicle, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, bool large)

###### public void RemoveFromGrid(ushort vehicle, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, bool large, int gridX, int gridZ)

###### public bool CreateParkedVehicle(out ushort parked, ref [ColossalFramework.Math.Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) r, [VehicleInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo) info, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [UnityEngine.Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) rotation, uint ownerCitizen)

###### public void ReleaseParkedVehicle(ushort parked)

###### private void ReleaseParkedVehicleImplementation(ushort parked, ref [VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked) data)

###### public void AddToGrid(ushort parked, ref [VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked) data)

###### public void AddToGrid(ushort parked, ref [VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked) data, int gridX, int gridZ)

###### public void RemoveFromGrid(ushort parked, ref [VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked) data)

###### public void RemoveFromGrid(ushort parked, ref [VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked) data, int gridX, int gridZ)

###### public bool RayCast([ColossalFramework.Math.Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) ray, [Vehicle.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Flags) ignoreFlags, [VehicleParked.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked.Flags) ignoreFlags2, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) hit, out ushort vehicleIndex, out ushort parkedIndex)

###### public void UpdateParkedVehicles(float minX, float minZ, float maxX, float maxZ)

###### protected void SimulationStepImpl(int subStep)

###### public [VehicleInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo) GetRandomVehicleInfo(ref [ColossalFramework.Math.Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) r, [ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

###### private void RefreshTransferVehicles()

###### public System.Collections.Generic.IEnumerator<bool> SetVehicleName(ushort vehicleID, string name)

###### public System.Collections.Generic.IEnumerator<bool> SetParkedVehicleName(ushort parkedID, string name)

###### public void UpdateData([SimulationManager.UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### public void GetData(FastList<[ColossalFramework.IO.IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)> data)

###### public string GetVehicleName(ushort vehicleID)

###### public string GetParkedVehicleName(ushort parkedID)

###### public string GetDefaultVehicleName(ushort vehicleID)

###### public string GetDefaultParkedVehicleName(ushort parkedID)

###### private string GenerateVehicleName(ushort vehicleID)

###### private string GenerateParkedVehicleName(ushort parkedID)

###### string ISimulationManager.GetName()

###### [ThreadProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadProfiler) ISimulationManager.GetSimulationProfiler()

###### void ISimulationManager.SimulationStep(int subStep)

###### string IRenderableManager.GetName()

###### [DrawCallData](https://github.com/cities-skylines/Assembly-CSharp/wiki/DrawCallData) IRenderableManager.GetDrawCallData()

###### void IRenderableManager.BeginRendering([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.EndRendering([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.BeginOverlay([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.EndOverlay([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.UndergroundOverlay([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IAudibleManager.PlayAudio([AudioManager.ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo)

