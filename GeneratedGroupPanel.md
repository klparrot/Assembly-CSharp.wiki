# public abstract class [GeneratedGroupPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedGroupPanel)
**Base Class**: [ToolsModifierControl](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolsModifierControl)  

## Fields
###### private int m_ObjectIndex

###### public [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_OptionsBar

###### public [UITextureAtlas](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureAtlas) m_DefaultInfoTooltipAtlas

###### protected [UITabstrip](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITabstrip) m_Strip

###### private static string kSubbarButtonTemplate

###### private static string kSubbarPanelTemplate

## Properties
###### public [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service { get; }

###### public string serviceName { get; }

###### public [GroupFilter](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedGroupPanel.GroupFilter) groupFilter { get; }

###### public Comparison\<[GroupInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedGroupPanel.GroupInfo)\> sortingMethod { get; }

## Constructors
###### static GeneratedGroupPanel()

## Methods
###### protected bool IsServiceValid([PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) info)

###### private bool IsPlacementRelevant([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info)

###### private bool IsPlacementRelevant([BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info)

###### private bool IsPlacementRelevant([TransportInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportInfo) info)

###### private bool IsPlacementRelevant([TreeInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeInfo) info)

###### private bool IsPlacementRelevant([PropInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo) info)

###### private bool FilterWonders([GroupFilter](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedGroupPanel.GroupFilter) filter, [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info)

###### protected int SortByOrder([GroupInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedGroupPanel.GroupInfo) a, [GroupInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedGroupPanel.GroupInfo) b)

###### protected [GroupInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedGroupPanel.GroupInfo) CreateGroupInfo(string name, [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) info)

###### protected int GetCategoryOrder(string name)

###### private void AddGroup([PoolList](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.PoolList`1)\<[GroupInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedGroupPanel.GroupInfo)\> groupItems, [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) info)

###### private [PoolList](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.PoolList`1)\<[GroupInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedGroupPanel.GroupInfo)\> CollectAssets([GroupFilter](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedGroupPanel.GroupFilter) filter, Comparison\<[GroupInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedGroupPanel.GroupInfo)\> comparison)

###### public void PopulateGroups()

###### public void PopulateGroups([GroupFilter](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedGroupPanel.GroupFilter) filter)

###### public void PopulateGroups([GroupFilter](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedGroupPanel.GroupFilter) filter, Comparison\<[GroupInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedGroupPanel.GroupInfo)\> comparison)

###### protected void CreateGroupItem([GroupInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedGroupPanel.GroupInfo) info, string localeID)

###### private void Awake()

###### protected void DefaultGroup(string name)

###### protected static string GetUnlockText([SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) service)

###### protected static string GetUnlockText([Feature](https://github.com/cities-skylines/Assembly-CSharp/wiki/UnlockManager.Feature) feature)

###### protected [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) SpawnButtonEntry([UITabstrip](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITabstrip) strip, string name, string category, bool isDefaultCategory, string localeID, string spriteBase, bool enabled, bool forceFillContainer)

###### protected [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) SpawnButtonEntry([UITabstrip](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITabstrip) strip, string name, string category, bool isDefaultCategory, string localeID, string unlockText, string spriteBase, bool enabled, bool forceFillContainer)

###### public void RefreshPanel()

###### protected bool CustomRefreshPanel()

###### protected void OnVisibilityChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool isVisible)

