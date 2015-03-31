# public abstract class [GeneratedScrollPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedScrollPanel)
**Base Class**: [GeneratedPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedPanel)  

## Fields
###### private [UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_ScrollablePanel

###### public [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_OptionsBar

###### public [UITextureAtlas](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureAtlas) m_DefaultInfoTooltipAtlas

###### private string m_Category

###### protected int m_SelectedIndex

###### private int m_LastSelectedIndex

###### private int m_ObjectIndex

###### protected [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_PathsOptionPanel

###### protected [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_RoadsOptionPanel

###### protected [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_ZoningOptionPanel

###### protected [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_DistrictOptionPanel

###### protected [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_TracksOptionPanel

###### protected [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_TunnelsOptionPanel

###### private static string kPlaceableItemTemplate

## Properties
###### public string category { set; }

###### public IList\<[UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent)\> childComponents { get; }

###### public [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service { get; }

###### public [UIVerticalAlignment](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIVerticalAlignment) buttonsAlignment { get; }

###### protected [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) roadsOptionPanel { get; }

###### protected [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) pathsOptionPanel { get; }

###### protected [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) tracksOptionPanel { get; }

###### protected [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) tunnelsOptionPanel { get; }

###### protected [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) zoningOptionPanel { get; }

###### protected [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) districtOptionPanel { get; }

###### public int selectedIndex { get; set; }

## Constructors
###### static GeneratedScrollPanel()

## Methods
###### protected bool IsCategoryValid(string target, bool ignore)

###### public void RefreshPanel()

###### protected void Awake()

###### private void ResetTools()

###### private void SelectByIndex(int value)

###### protected int ItemsGenericSort([PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) a, [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) b)

###### protected int ItemsTypeSort([PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) a, [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) b)

###### protected int ItemsTypeReverseSort([PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) a, [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) b)

###### protected void OnVisibilityChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool isVisible)

###### protected void OnMouseUp([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### protected void OnShow()

###### protected void OnHide()

###### protected void OnButtonClicked([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp)

###### protected void OnClick([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void ShowSelectedIndex()

###### protected [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) SpawnEntry(string name, string tooltip, string thumbnail, [UITextureAtlas](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureAtlas) atlas, [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) tooltipBox, bool enabled)

###### protected [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) CreateButton(string name, string tooltip, string baseIconName, int index)

###### protected [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) CreateButton(string name, string tooltip, string baseIconName, int index, [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) tooltipBox)

###### protected [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) CreateButton(string name, string tooltip, string baseIconName, int index, [UITextureAtlas](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureAtlas) atlas, [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) tooltipBox, bool enabled)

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

###### private bool FilterWonders([AssetFilter](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedScrollPanel.AssetFilter) filter, [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info)

###### private [PoolList](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.PoolList`1)\<[PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo)\> CollectAssets([AssetFilter](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedScrollPanel.AssetFilter) filter, Comparison\<[PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo)\> comparison, bool ignoreCategories)

###### private void CreateAssetItem([PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) info)

###### public void PopulateAssets()

###### public void PopulateAssets([AssetFilter](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedScrollPanel.AssetFilter) filter)

###### public void PopulateAssets([AssetFilter](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedScrollPanel.AssetFilter) filter, Comparison\<[PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo)\> comparison)

###### public void PopulateAssets([AssetFilter](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedScrollPanel.AssetFilter) filter, Comparison\<[PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo)\> comparison, bool ignoreCategories)

###### public void OnTooltipEnter([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### public void OnTooltipHover([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

