# [GeneratedScrollPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedScrollPanel)
**Base Class**: [GeneratedPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedPanel)  

## Fields
###### private [ColossalFramework.UI.UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_ScrollablePanel

###### public [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_OptionsBar

###### public [ColossalFramework.UI.UITextureAtlas](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureAtlas) m_DefaultInfoTooltipAtlas

###### private string m_Category

###### protected int m_SelectedIndex

###### private int m_LastSelectedIndex

###### private int m_ObjectIndex

###### protected [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_PathsOptionPanel

###### protected [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_RoadsOptionPanel

###### protected [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_ZoningOptionPanel

###### protected [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_DistrictOptionPanel

###### protected [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_TracksOptionPanel

###### protected [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_TunnelsOptionPanel

###### private static string kPlaceableItemTemplate

## Properties
###### public string category { set; }

###### public System.Collections.Generic.IList<[ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent)> childComponents { get; }

###### public [ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service { get; }

###### public [ColossalFramework.UI.UIVerticalAlignment](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIVerticalAlignment) buttonsAlignment { get; }

###### protected [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) roadsOptionPanel { get; }

###### protected [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) pathsOptionPanel { get; }

###### protected [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) tracksOptionPanel { get; }

###### protected [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) tunnelsOptionPanel { get; }

###### protected [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) zoningOptionPanel { get; }

###### protected [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) districtOptionPanel { get; }

###### public int selectedIndex { get; set; }

## Methods
###### protected bool IsCategoryValid(string target, bool ignore)

###### public void RefreshPanel()

###### protected void Awake()

###### private void ResetTools()

###### private void SelectByIndex(int value)

###### protected int ItemsGenericSort([PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) a, [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) b)

###### protected int ItemsTypeSort([PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) a, [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) b)

###### protected int ItemsTypeReverseSort([PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) a, [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) b)

###### protected void OnVisibilityChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool isVisible)

###### protected void OnMouseUp([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### protected void OnShow()

###### protected void OnHide()

###### protected void OnButtonClicked([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp)

###### protected void OnClick([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void ShowSelectedIndex()

###### protected [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) SpawnEntry(string name, string tooltip, string thumbnail, [ColossalFramework.UI.UITextureAtlas](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureAtlas) atlas, [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) tooltipBox, bool enabled)

###### protected [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) CreateButton(string name, string tooltip, string baseIconName, int index)

###### protected [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) CreateButton(string name, string tooltip, string baseIconName, int index, [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) tooltipBox)

###### protected [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) CreateButton(string name, string tooltip, string baseIconName, int index, [ColossalFramework.UI.UITextureAtlas](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureAtlas) atlas, [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) tooltipBox, bool enabled)

###### private void Update()

###### private void UpdateNoMoneyOrAlreadyPlacedNotification()

###### protected void Start()

###### protected bool IsPlacementRelevant([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info)

###### protected bool IsPlacementRelevant([BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info)

###### protected bool IsPlacementRelevant([TransportInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportInfo) info)

###### protected bool IsPlacementRelevant([TreeInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeInfo) info)

###### protected bool IsPlacementRelevant([PropInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo) info)

###### protected bool IsServiceValid([PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) info)

###### protected bool IsServiceValid([BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info)

###### protected bool IsServiceValid([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info)

###### protected bool IsServiceValid([PropInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo) info)

###### protected bool IsServiceValid([TreeInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeInfo) info)

###### protected bool IsServiceValid([TransportInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportInfo) info)

###### private bool FilterWonders([GeneratedScrollPanel.AssetFilter](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedScrollPanel.AssetFilter) filter, [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info)

###### private ColossalFramework.PoolList<[PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo)> CollectAssets([GeneratedScrollPanel.AssetFilter](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedScrollPanel.AssetFilter) filter, System.Comparison<[PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo)> comparison, bool ignoreCategories)

###### private void CreateAssetItem([PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) info)

###### public void PopulateAssets()

###### public void PopulateAssets([GeneratedScrollPanel.AssetFilter](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedScrollPanel.AssetFilter) filter)

###### public void PopulateAssets([GeneratedScrollPanel.AssetFilter](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedScrollPanel.AssetFilter) filter, System.Comparison<[PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo)> comparison)

###### public void PopulateAssets([GeneratedScrollPanel.AssetFilter](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedScrollPanel.AssetFilter) filter, System.Comparison<[PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo)> comparison, bool ignoreCategories)

###### public void OnTooltipEnter([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### public void OnTooltipHover([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void <Awake>m__23([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) c, int idx)

