# [DecorationPropertiesPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/DecorationPropertiesPanel)
**Base Class**: [ToolsModifierControl](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolsModifierControl)  

## Fields
###### private [ColossalFramework.UI.UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_Container

###### private [ColossalFramework.UI.UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_CellWidth

###### private [ColossalFramework.UI.UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_CellLength

###### private float m_DefaultGroupHeight

###### private System.Collections.Generic.Dictionary<string, [DecorationPropertiesPanel.GroupInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/DecorationPropertiesPanel.GroupInfo)> m_GroupStates

###### private static string kPropertyTemplate

###### private static string kGroupPropertyTemplate

###### private static string kColorPropertyTemplate

###### private static DecorationPropertiesPanel.MatInfo[] matProps

## Methods
###### private void Awake()

###### private void Start()

###### private void OnEnable()

###### private void OnDisable()

###### private void Clear()

###### private void RebuildSizes([PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) info)

###### private void RefreshSize([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int id)

###### private void RefreshSize([PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) info)

###### private int PropertySort(System.Reflection.FieldInfo a, System.Reflection.FieldInfo b)

###### private void Refresh([PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) info)

###### private float CalculatePropertiesHeight([ColossalFramework.UI.UIPanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIPanel) comp)

###### private float CalculateHeight([ColossalFramework.UI.UIPanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIPanel) container)

###### private void OnGroupClicked([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private float GetUniformComponent([UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) mat, string uniform)

###### private void OnConfirmColor([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color)

###### private void OnConfirmMaterialChange([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, string text)

###### private void OnConfirmChange([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, string text)

