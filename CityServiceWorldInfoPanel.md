# [CityServiceWorldInfoPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/CityServiceWorldInfoPanel)
**Base Class**: [BuildingWorldInfoPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingWorldInfoPanel)  

## Fields
###### private [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_BudgetButton

###### private [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_EmptyButton

###### private [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_MoveButton

###### private [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_MovingPanel

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_Type

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_Status

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_Upkeep

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_Thumbnail

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_BuildingInfo

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_BuildingDesc

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_BuildingService

###### private bool m_IsRelocating

## Properties
###### public [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) movingPanel { get; }

###### public bool isCityServiceEnabled { get; set; }

###### public bool isEmptying { get; set; }

## Methods
###### protected void Start()

###### private System.Collections.IEnumerator ToggleBuilding(ushort id, bool value)

###### private System.Collections.IEnumerator ToggleEmptying(ushort id, bool value)

###### private void OnMovingPanelCloseClicked([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void TempHide()

###### public void TempShow([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPosition, [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) instanceID)

###### private void Update()

###### private void RelocateCompleted([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) newID)

###### protected void OnHide()

###### protected void UpdateBindings()

###### public void SetSpecialActionButtonImages()

###### public void OnBudgetClicked()

###### public void OnSpecialActionClicked()

###### public void OnRelocateBuilding()

###### private void <TempHide>m__A5(float val)

###### private void <TempHide>m__A6()

###### private void <TempShow>m__A7(float val)

