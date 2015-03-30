# [GuideManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideManager)
**Base Class**: SimulationManagerBase<[GuideManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideManager), [GuideController](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideController)>  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### private [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_tutorialPanel

###### private [GuideTriggerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideTriggerBase) m_currentTrigger

###### private float m_tutorialTimeout

###### private bool m_canShowTutorial

###### private bool m_tutorialOpened

###### private bool m_tutorialDisabled

###### private bool m_tutorialMessages

###### private [ColossalFramework.SavedBool](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedBool) m_TutorialMessages

###### public ServiceTypeGuide[] m_serviceNotUsed

###### public ServiceTypeGuide[] m_serviceNeeded

###### public [GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) m_cameraNotZoomed

###### public [GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) m_cameraNotMoved

###### public [GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) m_cameraNotRotated

###### public [GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) m_cameraNotTilted

###### public [GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) m_speedNotUsed

###### public [GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) m_speedNotUsed2

###### public [GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) m_infoviewNotUsed

###### public [GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) m_notEnoughMoney

###### public [BuildingTypeGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingTypeGuide) m_deathCareNeeded

###### public [GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) m_bulldozerNotUsed

###### public [GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) m_worldInfoNotUsed

###### public [GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) m_renameNotUsed

###### public [GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) m_zonedBuildingInfo

## Properties
###### public bool TutorialDisabled { get; set; }

## Methods
###### protected void Awake()

###### public void InitializeProperties([GuideController](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideController) properties)

###### public void DestroyProperties([GuideController](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideController) properties)

###### private void Update()

###### private void ShowTutorialPanel([GuideTriggerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideTriggerBase) trigger, [GuideTriggerBase.ActivationInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideTriggerBase.ActivationInfo) activationInfo)

###### private void HideTutorialPanel([GuideTriggerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideTriggerBase) trigger)

###### public void InfoViewUsed()

###### private System.Collections.IEnumerator DisableGuide([GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) guide)

###### public bool CanActivate([GuideInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideInfo) guideInfo)

###### public void Activate([GuideTriggerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideTriggerBase) trigger, [GuideTriggerBase.ActivationInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideTriggerBase.ActivationInfo) activationInfo)

###### public void Deactivate([GuideTriggerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideTriggerBase) trigger)

###### protected void SimulationStepImpl(int subStep)

###### private void ServiceStep([GuideController](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideController) guideController, [ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service)

###### public void GetData(FastList<[ColossalFramework.IO.IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)> data)

###### public void UpdateData([SimulationManager.UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### private void <SimulationStepImpl>m__142()

###### string ISimulationManager.GetName()

###### [ThreadProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadProfiler) ISimulationManager.GetSimulationProfiler()

###### void ISimulationManager.SimulationStep(int subStep)

