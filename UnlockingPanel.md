# [UnlockingPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/UnlockingPanel)
**Base Class**: [ToolsModifierControl](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolsModifierControl)  

## Fields
###### private ColossalFramework.PositionData`1[UnlockManager.Feature][] kFeatures

###### private ColossalFramework.PositionData`1[UnlockManager.Feature][] kMonumentsFeatures

###### private ColossalFramework.PositionData`1[ItemClass.Service][] kServices

###### private ColossalFramework.PositionData`1[ItemClass.SubService][] kSubServices

###### private ColossalFramework.PositionData`1[ItemClass.Zone][] kZones

###### private ColossalFramework.PositionData`1[DistrictPolicies.Policies][] kIndustryPolicies

###### private ColossalFramework.PositionData`1[DistrictPolicies.Policies][] kServicesPolicies

###### private ColossalFramework.PositionData`1[DistrictPolicies.Policies][] kTaxationPolicies

###### private ColossalFramework.PositionData`1[DistrictPolicies.Policies][] kCityPlanningPolicies

###### private ColossalFramework.PositionData`1[DistrictPolicies.Types][] kPolicyTypes

###### private int m_CurrentMonumentCategory

###### private MilestoneInfo[] m_MonumentsCategoryMilestoneInfo

###### private bool m_hasLandmarks

###### public float m_ShowHideTime

###### public [UnityEngine.ParticleSystem](http://docs.unity3d.com/ScriptReference/ParticleSystem.html) m_Fireworks

###### public int m_RenderQueueOffset

###### private [UnityEngine.Material[]](http://docs.unity3d.com/ScriptReference/Material.html) m_FireworkMaterials

###### protected [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_TSBar

###### private [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_Trigger

###### private [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_StartPosition

###### private [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_StartSize

###### private [MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) m_CurrentMilestone

###### private bool m_IsModal

###### private [ColossalFramework.UI.UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_MilestoneContainer

###### private [ColossalFramework.UI.UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_MonumentsContainer

###### private [ColossalFramework.UI.UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_WondersContainer

###### private [ColossalFramework.UI.UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_AchievementsContainer

###### private [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_AchievementsTab

###### private [ColossalFramework.UI.UITextureSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureSprite) m_Congrats

###### private [ColossalFramework.UI.UIProgressBar](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIProgressBar) m_MilestoneProgress

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_MilestoneProgressText

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_MilestoneTitle

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_MilestoneDesc

###### private [ColossalFramework.UI.UIProgressBar](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIProgressBar) m_MonumentProgress

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_MonumentProgressText

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_MonumentTitle

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_MonumentDesc

###### private [ColossalFramework.UI.UITabstrip](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITabstrip) m_Tabstrip

###### private System.Collections.Generic.List<[BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo)> m_Monuments

###### private System.Collections.Generic.List<[BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo)> m_Wonders

###### private static string kWonderRequirementTemplate

###### private static string kUnlockMonumentTemplate

###### private static string kMonumentRequirementTemplate

###### private static string kUnlockWonderTemplate

###### private static string kUnlockItemTemplate

###### private static string kUnlockAchievementTemplate

###### private static string kUnlockServiceTemplate

###### private static string kUnlockTitleTemplate

###### private static string[] kMonumentCategories

###### private static System.Action <>f__am$cache31

###### private static System.Action <>f__am$cache32

###### private static System.Action <>f__am$cache33

## Properties
###### public bool canPreviousMilestone { get; }

###### public bool canNextMilestone { get; }

###### public bool canPreviousMonumentCategory { get; }

###### public bool canNextMonumentCategory { get; }

###### public int population { get; }

###### public bool isVisible { get; }

###### public float milestoneProgress { get; }

## Methods
###### private void SetCurrentMilestone()

###### private void SetCurrentMilestone(bool justUnlocked)

###### private void OnLevelLoaded([SimulationManager.UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### protected static string GetUnlockText([ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service)

###### protected static string GetUnlockText([UnlockManager.Feature](https://github.com/cities-skylines/Assembly-CSharp/wiki/UnlockManager.Feature) feature)

###### private void MilestoneUpdated()

###### private void OnEnable()

###### private void OnDisable()

###### private void Awake()

###### private void OnMilestonePanelVisible([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### private void OnMilestoneGroupChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### private void OnResolutionChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) previousResolution, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) currentResolution)

###### public void Toggle()

###### public void PreviousMilestone()

###### public void NextMilestone()

###### private void CacheLoadedAssets()

###### public void PreviousMonumentCategory()

###### public void NextMonumentCategory()

###### private void RefreshMonumentsPanel()

###### private void PopulateWonders()

###### private void RefreshMilestonesPanel()

###### private void AddUnlockTitle(string template, string title)

###### private void AddUnlockMonument(string template, string name, [ColossalFramework.UI.UITextureAtlas](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureAtlas) atlas, string thumbnail, string group, [MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) info, string tooltip, [MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) topLevelInfo)

###### private void AddUnlockWonder(string template, string name, [ColossalFramework.UI.UITextureAtlas](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureAtlas) atlas, string thumbnail, string group, [MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) info, string tooltip)

###### private void AddUnlockItem(string template, [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) prefabInfo)

###### private void AddUnlockService(string template, ColossalFramework.PositionData<[DistrictPolicies.Policies](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Policies)> policy)

###### private void AddUnlockService(string template, ColossalFramework.PositionData<[DistrictPolicies.Types](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Types)> type)

###### private void AddUnlockService(string template, ColossalFramework.PositionData<[UnlockManager.Feature](https://github.com/cities-skylines/Assembly-CSharp/wiki/UnlockManager.Feature)> feature)

###### private void AddUnlockService(string template, ColossalFramework.PositionData<[ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service)> service)

###### private void AddUnlockService(string template, ColossalFramework.PositionData<[ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService)> service)

###### private void AddUnlockItem(string template, string name, string localizedName, [ColossalFramework.UI.UITextureAtlas](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureAtlas) atlas, string thumbnail, string group, string tooltip)

###### private void AddUnlockService(string template, string name, string localizedName, [ColossalFramework.UI.UITextureAtlas](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureAtlas) atlas, string thumbnail, string tooltip)

###### private void Update()

###### private [ColossalFramework.UI.UICheckBox](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UICheckBox) FindCheckbox(System.Collections.Generic.IList<[ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent)> components, [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) search)

###### private void RefreshMonumentsStatus(bool unlocked)

###### private void RefreshAchievements()

###### private void RefreshWondersStatus()

###### private void SetFireWorksRenderQueue(int rdrq)

###### public [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) ShowModal()

###### private void PopModal([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp)

###### public [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) Show()

###### public [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) Hide()

###### public void OnKeyDown([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIKeyEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

###### public void OnClosed()

###### private static void <ShowModal>m__9A()

###### private void <Show>m__9C(float val)

###### private static void <Hide>m__9E()

###### private static void <Hide>m__9F()

###### private void <Hide>m__A0(float val)

###### private void <Hide>m__A1()

