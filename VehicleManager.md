# public class [VehicleManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleManager)
**Base Class**: [SimulationManagerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManagerBase`2)\<[VehicleManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleManager), [VehicleProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleProperties)\>  
**Implements**: [IAudibleManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IAudibleManager)  
**Implements**: [IRenderableManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IRenderableManager)  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### public int m_vehicleCount

###### public int m_parkedCount

###### public int m_infoCount

###### public [Array16](https://github.com/cities-skylines/Assembly-CSharp/wiki/Array16`1)\<[Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle)\> m_vehicles

###### public [Array16](https://github.com/cities-skylines/Assembly-CSharp/wiki/Array16`1)\<[VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked)\> m_parkedVehicles

###### public ulong[] m_updatedParked

###### public bool m_parkedUpdated

###### public ushort[] m_vehicleGrid

###### public ushort[] m_vehicleGrid2

###### public ushort[] m_parkedGrid

###### public [MaterialPropertyBlock](http://docs.unity3d.com/ScriptReference/MaterialPropertyBlock.html) m_materialBlock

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

###### public [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_lodRgbAtlas

###### public [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_lodXysAtlas

###### public [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_lodAciAtlas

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
###### private static int GetTransferIndex([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

###### protected void Awake()

###### private void OnDestroy()

###### public void InitializeProperties([VehicleProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleProperties) properties)

###### public void DestroyProperties([VehicleProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleProperties) properties)

###### public void InitRenderData()

###### private IEnumerator InitRenderDataImpl()

###### protected void EndRenderingImpl([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void PlayAudioImpl([ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo)

###### public bool CreateVehicle(out ushort vehicle, ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) r, [VehicleInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo) info, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [TransferReason](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferReason) type, bool transferToSource, bool transferToTarget)

###### public void ReleaseVehicle(ushort vehicle)

###### private void ReleaseVehicleImplementation(ushort vehicle, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### public void AddToGrid(ushort vehicle, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, bool large)

###### public void AddToGrid(ushort vehicle, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, bool large, int gridX, int gridZ)

###### public void RemoveFromGrid(ushort vehicle, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, bool large)

###### public void RemoveFromGrid(ushort vehicle, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, bool large, int gridX, int gridZ)

###### public bool CreateParkedVehicle(out ushort parked, ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) r, [VehicleInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo) info, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) rotation, uint ownerCitizen)

###### public void ReleaseParkedVehicle(ushort parked)

###### private void ReleaseParkedVehicleImplementation(ushort parked, ref [VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked) data)

###### public void AddToGrid(ushort parked, ref [VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked) data)

###### public void AddToGrid(ushort parked, ref [VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked) data, int gridX, int gridZ)

###### public void RemoveFromGrid(ushort parked, ref [VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked) data)

###### public void RemoveFromGrid(ushort parked, ref [VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked) data, int gridX, int gridZ)

###### public bool RayCast([Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) ray, [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Flags) ignoreFlags, [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked.Flags) ignoreFlags2, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) hit, out ushort vehicleIndex, out ushort parkedIndex)

###### public void UpdateParkedVehicles(float minX, float minZ, float maxX, float maxZ)

###### protected void SimulationStepImpl(int subStep)

###### public [VehicleInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo) GetRandomVehicleInfo(ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) r, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

###### private void RefreshTransferVehicles()

###### public IEnumerator\<bool\> SetVehicleName(ushort vehicleID, string name)

###### public IEnumerator\<bool\> SetParkedVehicleName(ushort parkedID, string name)

###### public void UpdateData([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### public void GetData([FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)\> data)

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

###### void IRenderableManager.BeginRendering([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.EndRendering([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.BeginOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.EndOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.UndergroundOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IAudibleManager.PlayAudio([ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo)

