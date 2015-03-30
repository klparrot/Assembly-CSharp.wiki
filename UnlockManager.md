# [UnlockManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/UnlockManager)
**Base Class**: SimulationManagerBase<[UnlockManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/UnlockManager), [UnlockController](https://github.com/cities-skylines/Assembly-CSharp/wiki/UnlockController)>  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### private bool m_checkingMilestones

###### private bool m_milestoneChanged

###### private bool m_referencedMilestoneChanged

###### public [MilestonesWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestonesWrapper) m_MilestonesWrapper

###### public [GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) m_milestonesNotUsedGuide

###### public FastList<[MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo)> m_checkMilestones

###### public System.Collections.Generic.Dictionary<string, [MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo)> m_allMilestones

###### private [UnlockingPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/UnlockingPanel) m_UnlockingPanel

###### private System.Action m_milestonesUpdated

## Methods
###### public void add_m_milestonesUpdated(System.Action value)

###### public void remove_m_milestonesUpdated(System.Action value)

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

###### private void CheckMilestones(MilestoneInfo[] infos, int frame)

###### private void CheckAllMilestones()

###### private void CheckMilestones(MilestoneInfo[] infos)

###### public void GetData(FastList<[ColossalFramework.IO.IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)> data)

###### public void UpdateData([SimulationManager.UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### public void LateUpdateData([SimulationManager.UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### public static void ResetMilestones(MilestoneInfo[] infos, bool onlyUnwritten)

###### public static void SerializeMilestones([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s, MilestoneInfo[] infos)

###### public static MilestoneInfo.Data[] DeserializeMilestones([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public static void AfterDeserializeMilestones([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s, MilestoneInfo[] infos, MilestoneInfo.Data[] data)

###### public bool Unlocked([MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) milestone)

###### public [MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) GetCurrentMilestone()

###### public bool Unlocked([UnlockManager.Feature](https://github.com/cities-skylines/Assembly-CSharp/wiki/UnlockManager.Feature) feature)

###### public bool Unlocked(int areaIndex)

###### public bool Unlocked([ItemClass.Zone](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Zone) zone)

###### public bool Unlocked([ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service)

###### public bool Unlocked([ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService)

###### public bool Unlocked([DistrictPolicies.Types](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Types) type)

###### public [MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) GetMilestone([DistrictPolicies.Policies](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Policies) policy)

###### public bool Unlocked([DistrictPolicies.Policies](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Policies) policy)

###### public bool Unlocked([InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### private void <UnlockAllProgressionMilestones>m__14F()

###### private void <UnlockAllMonumentMilestones>m__150()

###### private void <UnlockAllWonderMilestones>m__151()

###### private void <CheckMilestone>m__152()

###### private void <LateUpdateData>m__156()

###### string ISimulationManager.GetName()

###### [ThreadProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadProfiler) ISimulationManager.GetSimulationProfiler()

###### void ISimulationManager.SimulationStep(int subStep)

