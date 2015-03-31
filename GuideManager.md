# public class [GuideManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideManager)
**Base Class**: [SimulationManagerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManagerBase`2)\<[GuideManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideManager), [GuideController](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideController)\>  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### private [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_tutorialPanel

###### private [GuideTriggerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideTriggerBase) m_currentTrigger

###### private float m_tutorialTimeout

###### private bool m_canShowTutorial

###### private bool m_tutorialOpened

###### private bool m_tutorialDisabled

###### private bool m_tutorialMessages

###### private [SavedBool](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedBool) m_TutorialMessages

###### public [ServiceTypeGuide[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/ServiceTypeGuide) m_serviceNotUsed

###### public [ServiceTypeGuide[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/ServiceTypeGuide) m_serviceNeeded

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

###### private void ShowTutorialPanel([GuideTriggerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideTriggerBase) trigger, [ActivationInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideTriggerBase.ActivationInfo) activationInfo)

###### private void HideTutorialPanel([GuideTriggerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideTriggerBase) trigger)

###### public void InfoViewUsed()

###### private IEnumerator DisableGuide([GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) guide)

###### public bool CanActivate([GuideInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideInfo) guideInfo)

###### public void Activate([GuideTriggerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideTriggerBase) trigger, [ActivationInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideTriggerBase.ActivationInfo) activationInfo)

###### public void Deactivate([GuideTriggerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideTriggerBase) trigger)

###### protected void SimulationStepImpl(int subStep)

###### private void ServiceStep([GuideController](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideController) guideController, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service)

###### public void GetData([FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)\> data)

###### public void UpdateData([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### string ISimulationManager.GetName()

###### [ThreadProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadProfiler) ISimulationManager.GetSimulationProfiler()

###### void ISimulationManager.SimulationStep(int subStep)

