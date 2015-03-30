# [PopulationInfoViewPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/PopulationInfoViewPanel)
**Base Class**: [InfoViewPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoViewPanel)  

## Fields
###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_ChildColor

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_TeenColor

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_YoungColor

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_AdultColor

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_SeniorColor

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_BirthLabel

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_DeathLabel

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_ChildLegend

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_TeenLegend

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_YoungLegend

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_AdultLegend

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_SeniorLegend

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_Population

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_Workers

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_Workplaces

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_Unemployment

###### private [ColossalFramework.UI.UIRadialChart](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIRadialChart) m_AgeChart

###### private bool m_initialized

## Properties
###### public int population { get; }

###### public int workers { get; }

###### public int workplaces { get; }

###### public int unemployed { get; }

## Methods
###### protected void Start()

###### private static int GetValue(int value, int total)

###### protected void UpdatePanel()

