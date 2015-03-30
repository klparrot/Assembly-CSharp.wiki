# public abstract class [InfoViewsPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoViewsPanel)
**Base Class**: [ToolsModifierControl](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolsModifierControl)  

## Fields
###### public [UITextureAtlas](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureAtlas) m_Atlas

###### public [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_ChildContainer

###### public [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_ParentButton

###### private int m_ObjectIndex

###### protected int m_SelectedIndex

###### private [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_AdvisorFocus

###### private static string kInfoViewButtonTemplate

## Properties
###### public bool isVisible { get; }

###### public int selectedIndex { get; set; }

## Constructors
###### static InfoViewsPanel()

## Methods
###### protected void ShowSelectedIndex()

###### protected void SelectByIndex(int value, bool focusAdvisor)

###### protected void OnMouseUp([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void SetAdvisorFocus(int idx)

###### private void UpdateAdvisor()

###### protected void OnEnable()

###### protected void OnDisable()

###### public void CleanPanel()

###### public void RefreshPanel()

###### protected [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) SpawnButtonEntry(string name, string spriteBase, string localeID, int index, bool enabled)

###### protected void OnVisibilityChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### protected void OnClick([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### protected void OnButtonClicked(int index)

###### private void Update()

###### private void Awake()

