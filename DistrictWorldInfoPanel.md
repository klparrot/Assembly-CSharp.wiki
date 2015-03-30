# [DistrictWorldInfoPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictWorldInfoPanel)
**Base Class**: [WorldInfoPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/WorldInfoPanel)  

## Fields
###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) m_LevelProgressColor

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) m_LevelCompleteColor

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_ChildColor

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_TeenColor

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_YoungColor

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_AdultColor

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_SeniorColor

###### private [ColossalFramework.UI.UIRadialChart](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIRadialChart) m_AgeChart

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_ChildLegend

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_TeenLegend

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_YoungLegend

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_AdultLegend

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_SeniorLegend

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_Specialization

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_SpecializationSprite

###### private [ColossalFramework.UI.UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_DistrictName

###### private [ColossalFramework.UI.UIRadialChart](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIRadialChart) m_ZoneChart

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_HappinessIcon

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_PopulationAmount

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_AverageLandValue

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_HouseholdsAmount

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_WorkersAmount

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_TouristsAmount

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_NoResidents

###### private [ColossalFramework.UI.UIPanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIPanel) m_ResidentialLevelProgress

###### private ColossalFramework.UI.UIProgressBar[] m_ResidentialLevels

###### private [ColossalFramework.UI.UIPanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIPanel) m_CommercialLevelProgress

###### private ColossalFramework.UI.UIProgressBar[] m_CommercialLevels

###### private [ColossalFramework.UI.UIPanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIPanel) m_IndustrialLevelProgress

###### private ColossalFramework.UI.UIProgressBar[] m_IndustrialLevels

###### private [ColossalFramework.UI.UIPanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIPanel) m_OfficeLevelProgress

###### private ColossalFramework.UI.UIProgressBar[] m_OfficeLevels

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_ResidentialNo

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_CommercialNo

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_IndustrialNo

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_OfficeNo

###### private [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_PoliciesButton

###### private [ColossalFramework.UI.UIPanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIPanel) m_PoliciesList

###### private static string kPolicyEntryTemplate

###### private static ColossalFramework.PositionData`1[DistrictPolicies.Policies][] kPolicies

###### private static ColossalFramework.PositionData`1[DistrictPolicies.Policies][] kIndustryPolicies

## Methods
###### protected void Start()

###### private void OnEnable()

###### private void OnDisable()

###### private void OnLevelLoaded([SimulationManager.UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### public void OnPoliciesClick()

###### private void OnRename([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, string text)

###### private System.Collections.IEnumerator SetName(string newName)

###### private string GetName()

###### protected void OnVisibilityChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool isVisible)

###### protected void OnSetTarget()

###### private static int GetValue(int value, int total)

###### private void UpdateLevel([ColossalFramework.UI.UIPanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIPanel) panel, ColossalFramework.UI.UIProgressBar[] bars, [ItemClass.Zone](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Zone) type, float val, bool exists)

###### private void CreatePoliciesTemplates()

###### private void UpdatePolicies()

###### private string GetSpecialization(out string spriteName)

###### protected void UpdateBindings()

