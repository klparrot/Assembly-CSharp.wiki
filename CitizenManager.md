# public class [CitizenManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenManager)
**Base Class**: [SimulationManagerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManagerBase`2)\<[CitizenManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenManager), [CitizenProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenProperties)\>  
**Implements**: [IAudibleManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IAudibleManager)  
**Implements**: [IRenderableManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IRenderableManager)  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### public int m_citizenCount

###### public int m_unitCount

###### public int m_instanceCount

###### public int m_infoCount

###### public [Array32](https://github.com/cities-skylines/Assembly-CSharp/wiki/Array32`1)\<[Citizen](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen)\> m_citizens

###### public [Array32](https://github.com/cities-skylines/Assembly-CSharp/wiki/Array32`1)\<[CitizenUnit](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenUnit)\> m_units

###### public [Array16](https://github.com/cities-skylines/Assembly-CSharp/wiki/Array16`1)\<[CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance)\> m_instances

###### public ushort[] m_citizenGrid

###### public [MaterialPropertyBlock](http://docs.unity3d.com/ScriptReference/MaterialPropertyBlock.html) m_materialBlock

###### public int ID_Color

###### public int ID_Speed

###### public int ID_State

###### public int[] ID_CitizenLocation

###### public int[] ID_CitizenColor

###### public [AudioGroup](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioGroup) m_audioGroup

###### public int m_citizenLayer

###### public int m_undergroundLayer

###### public int m_tempOldestOriginalResident

###### public int m_finalOldestOriginalResident

###### public int m_fullyEducatedOriginalResidents

###### private ushort[] m_groupCitizens

###### private ushort[] m_groupAnimals

###### private bool m_groupCitizensDirty

###### private ulong[] m_renderBuffer

###### public const float CITIZENGRID_CELL_SIZE = 8

###### public const int CITIZENGRID_RESOLUTION = 2160

###### public const int MAX_CITIZEN_COUNT = 1048576

###### public const int MAX_UNIT_COUNT = 524288

###### public const int MAX_INSTANCE_COUNT = 65536

## Methods
###### protected void Awake()

###### public void InitializeProperties([CitizenProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenProperties) properties)

###### public void DestroyProperties([CitizenProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenProperties) properties)

###### protected void EndRenderingImpl([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void PlayAudioImpl([ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo)

###### public bool CreateUnits(out uint firstUnit, ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) randomizer, ushort building, ushort vehicle, int homeCount, int workCount, int visitCount, int passengerCount, int studentCount)

###### public void ReleaseUnits(uint firstUnit)

###### private void ReleaseUnitImplementation(uint unit, ref [CitizenUnit](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenUnit) data)

###### private void ReleaseUnitCitizen(uint unit, ref [CitizenUnit](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenUnit) data, uint citizen)

###### public bool CreateCitizen(out uint citizen, int age, int family, ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) r)

###### public bool CreateCitizen(out uint citizen, int age, int family, ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) r, [Gender](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Gender) gender)

###### public void ReleaseCitizen(uint citizen)

###### private void ReleaseCitizenImplementation(uint citizen, ref [Citizen](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen) data)

###### public bool CreateCitizenInstance(out ushort instance, ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) randomizer, [CitizenInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInfo) info, uint citizen)

###### private void InitializeInstance(ushort instance, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data)

###### public void ReleaseCitizenInstance(ushort instance)

###### private void ReleaseCitizenInstanceImplementation(ushort instance, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data)

###### public void AddToGrid(ushort instance, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data)

###### public void AddToGrid(ushort instance, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data, int gridX, int gridZ)

###### public void RemoveFromGrid(ushort instance, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data)

###### public void RemoveFromGrid(ushort instance, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data, int gridX, int gridZ)

###### private int GetGroupIndex([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [Gender](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Gender) gender, [AgePhase](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.AgePhase) agePhase)

###### private int GetGroupIndex([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService)

###### public [CitizenInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInfo) GetGroupCitizenInfo(ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) r, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [Gender](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Gender) gender, [AgePhase](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.AgePhase) agePhase)

###### public [CitizenInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInfo) GetGroupAnimalInfo(ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) r, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService)

###### private void RefreshGroupCitizens()

###### public bool RayCast([Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) ray, [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance.Flags) ignoreFlags, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) hit, out ushort instanceIndex)

###### protected void SimulationStepImpl(int subStep)

###### public IEnumerator\<bool\> SetCitizenName(uint citizenID, string name)

###### public IEnumerator\<bool\> SetInstanceName(ushort instanceID, string name)

###### public void UpdateData([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### public void GetData([FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)\> data)

###### public string GetDefaultCitizenName(uint citizenID)

###### public string GetCitizenName(uint citizenID)

###### public string GetDefaultInstanceName(ushort instanceID)

###### public string GetInstanceName(ushort instanceID)

###### private string GenerateCitizenName(uint citizenID, byte family)

###### private string GenerateInstanceName(ushort instanceID, bool useCitizen)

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

