# public class [PopulationInfoViewPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/PopulationInfoViewPanel)
**Base Class**: [InfoViewPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoViewPanel)  

## Fields
###### public [Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_ChildColor

###### public [Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_TeenColor

###### public [Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_YoungColor

###### public [Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_AdultColor

###### public [Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_SeniorColor

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_BirthLabel

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_DeathLabel

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_ChildLegend

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_TeenLegend

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_YoungLegend

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_AdultLegend

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_SeniorLegend

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_Population

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_Workers

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_Workplaces

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_Unemployment

###### private [UIRadialChart](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIRadialChart) m_AgeChart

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

