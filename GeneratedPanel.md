# public abstract class [GeneratedPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedPanel)
**Base Class**: [ToolsModifierControl](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolsModifierControl)  

## Fields
###### protected static bool m_IsRefreshing

###### private static Dictionary\<int, [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent)\> m_TooltipHashMap

###### private static [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_Tooltip

###### private static [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_RoadTooltip

###### private static [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_AdvancedTooltip

###### private static [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_AdvancedTooltipDetail

## Properties
###### public static [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) tooltipBox { get; }

###### public static [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) roadTooltipBox { get; }

###### public static [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) advancedTooltipBox { get; }

###### public static [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) advancedDetailTooltipBox { get; }

## Constructors
###### static GeneratedPanel()

## Methods
###### public void CleanPanel()

###### public void RefreshPanel()

###### protected void Awake()

###### private void ComputeTooltipHashMap()

###### private void ComputeTooltipHashMap([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp)

###### public static [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) GetTooltipBox(int hash)

###### protected void OnDestroy()

###### protected void OnEnable()

###### protected void OnDisable()

