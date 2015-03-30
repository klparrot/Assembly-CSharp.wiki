# public class [DecorationPropertiesPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/DecorationPropertiesPanel)
**Base Class**: [ToolsModifierControl](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolsModifierControl)  

## Fields
###### private [UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_Container

###### private [UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_CellWidth

###### private [UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_CellLength

###### private float m_DefaultGroupHeight

###### private Dictionary\<string, [GroupInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/DecorationPropertiesPanel.GroupInfo)\> m_GroupStates

###### private static string kPropertyTemplate

###### private static string kGroupPropertyTemplate

###### private static string kColorPropertyTemplate

###### private static [MatInfo[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/DecorationPropertiesPanel.MatInfo) matProps

## Constructors
###### static DecorationPropertiesPanel()

## Methods
###### private void Awake()

###### private void Start()

###### private void OnEnable()

###### private void OnDisable()

###### private void Clear()

###### private void RebuildSizes([PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) info)

###### private void RefreshSize([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int id)

###### private void RefreshSize([PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) info)

###### private int PropertySort(FieldInfo a, FieldInfo b)

###### private void Refresh([PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) info)

###### private float CalculatePropertiesHeight([UIPanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIPanel) comp)

###### private float CalculateHeight([UIPanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIPanel) container)

###### private void OnGroupClicked([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private float GetUniformComponent([Material](http://docs.unity3d.com/ScriptReference/Material.html) mat, string uniform)

###### private void OnConfirmColor([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [Color](http://docs.unity3d.com/ScriptReference/Color.html) color)

###### private void OnConfirmMaterialChange([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, string text)

###### private void OnConfirmChange([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, string text)

