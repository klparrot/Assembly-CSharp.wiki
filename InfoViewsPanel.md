# [InfoViewsPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoViewsPanel)
**Base Class**: [ToolsModifierControl](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolsModifierControl)  

## Fields
###### public [ColossalFramework.UI.UITextureAtlas](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureAtlas) m_Atlas

###### public [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_ChildContainer

###### public [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_ParentButton

###### private int m_ObjectIndex

###### protected int m_SelectedIndex

###### private [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_AdvisorFocus

###### private static string kInfoViewButtonTemplate

## Properties
###### public bool isVisible { get; }

###### public int selectedIndex { get; set; }

## Methods
###### protected void ShowSelectedIndex()

###### protected void SelectByIndex(int value, bool focusAdvisor)

###### protected void OnMouseUp([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void SetAdvisorFocus(int idx)

###### private void UpdateAdvisor()

###### protected void OnEnable()

###### protected void OnDisable()

###### public void CleanPanel()

###### public void RefreshPanel()

###### protected [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) SpawnButtonEntry(string name, string spriteBase, string localeID, int index, bool enabled)

###### protected void OnVisibilityChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### protected void OnClick([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### protected void OnButtonClicked(int index)

###### private void Update()

###### private void Awake()

