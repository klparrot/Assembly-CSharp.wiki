# public class [UnlockingPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/UnlockingPanel)
**Base Class**: [ToolsModifierControl](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolsModifierControl)  

## Fields
###### private [PositionData`1[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.PositionData`1) kFeatures

###### private [PositionData`1[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.PositionData`1) kMonumentsFeatures

###### private [PositionData`1[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.PositionData`1) kServices

###### private [PositionData`1[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.PositionData`1) kSubServices

###### private [PositionData`1[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.PositionData`1) kZones

###### private [PositionData`1[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.PositionData`1) kIndustryPolicies

###### private [PositionData`1[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.PositionData`1) kServicesPolicies

###### private [PositionData`1[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.PositionData`1) kTaxationPolicies

###### private [PositionData`1[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.PositionData`1) kCityPlanningPolicies

###### private [PositionData`1[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.PositionData`1) kPolicyTypes

###### private int m_CurrentMonumentCategory

###### private [MilestoneInfo[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) m_MonumentsCategoryMilestoneInfo

###### private bool m_hasLandmarks

###### public float m_ShowHideTime

###### public [ParticleSystem](http://docs.unity3d.com/ScriptReference/ParticleSystem.html) m_Fireworks

###### public int m_RenderQueueOffset

###### private [Material[]](http://docs.unity3d.com/ScriptReference/Material.html) m_FireworkMaterials

###### protected [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_TSBar

###### private [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_Trigger

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_StartPosition

###### private [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_StartSize

###### private [MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) m_CurrentMilestone

###### private bool m_IsModal

###### private [UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_MilestoneContainer

###### private [UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_MonumentsContainer

###### private [UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_WondersContainer

###### private [UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_AchievementsContainer

###### private [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_AchievementsTab

###### private [UITextureSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureSprite) m_Congrats

###### private [UIProgressBar](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIProgressBar) m_MilestoneProgress

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_MilestoneProgressText

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_MilestoneTitle

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_MilestoneDesc

###### private [UIProgressBar](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIProgressBar) m_MonumentProgress

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_MonumentProgressText

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_MonumentTitle

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_MonumentDesc

###### private [UITabstrip](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITabstrip) m_Tabstrip

###### private List\<[BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo)\> m_Monuments

###### private List\<[BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo)\> m_Wonders

###### private static string kWonderRequirementTemplate

###### private static string kUnlockMonumentTemplate

###### private static string kMonumentRequirementTemplate

###### private static string kUnlockWonderTemplate

###### private static string kUnlockItemTemplate

###### private static string kUnlockAchievementTemplate

###### private static string kUnlockServiceTemplate

###### private static string kUnlockTitleTemplate

###### private static string[] kMonumentCategories

## Properties
###### public bool canPreviousMilestone { get; }

###### public bool canNextMilestone { get; }

###### public bool canPreviousMonumentCategory { get; }

###### public bool canNextMonumentCategory { get; }

###### public int population { get; }

###### public bool isVisible { get; }

###### public float milestoneProgress { get; }

## Constructors
###### static UnlockingPanel()

## Methods
###### private void SetCurrentMilestone()

###### private void SetCurrentMilestone(bool justUnlocked)

###### private void OnLevelLoaded([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### protected static string GetUnlockText([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service)

###### protected static string GetUnlockText([Feature](https://github.com/cities-skylines/Assembly-CSharp/wiki/UnlockManager.Feature) feature)

###### private void MilestoneUpdated()

###### private void OnEnable()

###### private void OnDisable()

###### private void Awake()

###### private void OnMilestonePanelVisible([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### private void OnMilestoneGroupChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### private void OnResolutionChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) previousResolution, [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) currentResolution)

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

###### private void AddUnlockMonument(string template, string name, [UITextureAtlas](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureAtlas) atlas, string thumbnail, string group, [MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) info, string tooltip, [MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) topLevelInfo)

###### private void AddUnlockWonder(string template, string name, [UITextureAtlas](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureAtlas) atlas, string thumbnail, string group, [MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) info, string tooltip)

###### private void AddUnlockItem(string template, [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) prefabInfo)

###### private void AddUnlockService(string template, [PositionData](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.PositionData`1)\<[Policies](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Policies)\> policy)

###### private void AddUnlockService(string template, [PositionData](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.PositionData`1)\<[Types](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Types)\> type)

###### private void AddUnlockService(string template, [PositionData](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.PositionData`1)\<[Feature](https://github.com/cities-skylines/Assembly-CSharp/wiki/UnlockManager.Feature)\> feature)

###### private void AddUnlockService(string template, [PositionData](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.PositionData`1)\<[Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service)\> service)

###### private void AddUnlockService(string template, [PositionData](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.PositionData`1)\<[SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService)\> service)

###### private void AddUnlockItem(string template, string name, string localizedName, [UITextureAtlas](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureAtlas) atlas, string thumbnail, string group, string tooltip)

###### private void AddUnlockService(string template, string name, string localizedName, [UITextureAtlas](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureAtlas) atlas, string thumbnail, string tooltip)

###### private void Update()

###### private [UICheckBox](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UICheckBox) FindCheckbox(IList\<[UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent)\> components, [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) search)

###### private void RefreshMonumentsStatus(bool unlocked)

###### private void RefreshAchievements()

###### private void RefreshWondersStatus()

###### private void SetFireWorksRenderQueue(int rdrq)

###### public [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) ShowModal()

###### private void PopModal([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp)

###### public [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) Show()

###### public [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) Hide()

###### public void OnKeyDown([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIKeyEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

###### public void OnClosed()

