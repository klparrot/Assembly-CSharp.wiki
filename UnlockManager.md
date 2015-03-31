# public class [UnlockManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/UnlockManager)
**Base Class**: [SimulationManagerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManagerBase`2)\<[UnlockManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/UnlockManager), [UnlockController](https://github.com/cities-skylines/Assembly-CSharp/wiki/UnlockController)\>  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### private bool m_checkingMilestones

###### private bool m_milestoneChanged

###### private bool m_referencedMilestoneChanged

###### public [MilestonesWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestonesWrapper) m_MilestonesWrapper

###### public [GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) m_milestonesNotUsedGuide

###### public [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo)\> m_checkMilestones

###### public Dictionary\<string, [MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo)\> m_allMilestones

###### private [UnlockingPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/UnlockingPanel) m_UnlockingPanel

###### private Action m_milestonesUpdated

## Methods
###### public void RegisterUnlockingPanel([UnlockingPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/UnlockingPanel) panel)

###### protected void Awake()

###### private void OnDestroy()

###### private void CreateRelay()

###### private void ReleaseRelay()

###### public void InitializeProperties([UnlockController](https://github.com/cities-skylines/Assembly-CSharp/wiki/UnlockController) properties)

###### public void DestroyProperties([UnlockController](https://github.com/cities-skylines/Assembly-CSharp/wiki/UnlockController) properties)

###### public void MilestonesUpdated()

###### public void MilestonCheckNeeded([MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) milestone)

###### public void UnlockAllProgressionMilestones()

###### public void UnlockAllMonumentMilestones()

###### public void UnlockAllWonderMilestones()

###### public int CheckMilestone([MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) milestone, bool forceUnlock, bool forceRelock)

###### private int CheckMilestoneImpl([MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) milestone, bool forceUnlock, bool forceRelock)

###### protected void SimulationStepImpl(int subStep)

###### private void CheckMilestones([MilestoneInfo[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) infos, int frame)

###### private void CheckAllMilestones()

###### private void CheckMilestones([MilestoneInfo[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) infos)

###### public void GetData([FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)\> data)

###### public void UpdateData([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### public void LateUpdateData([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### public static void ResetMilestones([MilestoneInfo[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) infos, bool onlyUnwritten)

###### public static void SerializeMilestones([DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s, [MilestoneInfo[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) infos)

###### public static [Data[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.Data) DeserializeMilestones([DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public static void AfterDeserializeMilestones([DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s, [MilestoneInfo[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) infos, [Data[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.Data) data)

###### public bool Unlocked([MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) milestone)

###### public [MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) GetCurrentMilestone()

###### public bool Unlocked([Feature](https://github.com/cities-skylines/Assembly-CSharp/wiki/UnlockManager.Feature) feature)

###### public bool Unlocked(int areaIndex)

###### public bool Unlocked([Zone](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Zone) zone)

###### public bool Unlocked([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service)

###### public bool Unlocked([SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService)

###### public bool Unlocked([Types](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Types) type)

###### public [MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) GetMilestone([Policies](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Policies) policy)

###### public bool Unlocked([Policies](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Policies) policy)

###### public bool Unlocked([InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### string ISimulationManager.GetName()

###### [ThreadProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadProfiler) ISimulationManager.GetSimulationProfiler()

###### void ISimulationManager.SimulationStep(int subStep)

