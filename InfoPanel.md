# public class [InfoPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoPanel)
**Base Class**: [ToolsModifierControl](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolsModifierControl)  

## Fields
###### private [UITextComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextComponent) m_MapName

###### private [Transform](http://docs.unity3d.com/ScriptReference/Transform.html) m_Light

###### private [UIHappinessWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/UIHappinessWrapper) m_HappinessIcon

###### private [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase) m_LastTool

###### private [InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) m_LastInfoMode

###### private [SubInfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.SubInfoMode) m_LastSubInfoMode

###### private static string[] sDemandIndexes

## Properties
###### private [Transform](http://docs.unity3d.com/ScriptReference/Transform.html) mainLight { get; }

###### public float lightDirection { get; set; }

###### public string residentialDemandTooltip { get; }

###### public string commercialDemandTooltip { get; }

###### public string workplaceDemandTooltip { get; }

###### public float residentialDemand { get; }

###### public float commercialDemand { get; }

###### public float workplaceDemand { get; }

###### public string happinessIcon { get; }

## Constructors
###### static InfoPanel()

## Methods
###### private void OnLevelLoaded([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### private void SetName()

###### private void Awake()

###### private void OnEnable()

###### private void OnDisable()

###### private string GetDemandIndex(int demand)

###### public void OnFreeCameraClick()

###### public void OnCityInfoClicked([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

