# public sealed class [PublicTransportWorldInfoPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/PublicTransportWorldInfoPanel)
**Base Class**: [WorldInfoPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/WorldInfoPanel)  

## Fields
###### public [Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_ChildColor

###### public [Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_TeenColor

###### public [Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_YoungColor

###### public [Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_AdultColor

###### public [Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_SeniorColor

###### private [UIRadialChart](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIRadialChart) m_AgeChart

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_ChildLegend

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_TeenLegend

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_YoungLegend

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_AdultLegend

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_SeniorLegend

###### private [UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_VehicleType

###### private [UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_NameField

###### private [UIColorField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIColorField) m_ColorField

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_Passengers

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_VehicleAmount

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_Type

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_TripSaved

###### private static string[] sLineType

## Constructors
###### static PublicTransportWorldInfoPanel()

## Methods
###### protected void Start()

###### private void IconChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, string text)

###### private void OnRename([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, string text)

###### private void OnColorChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [Color](http://docs.unity3d.com/ScriptReference/Color.html) color)

###### private IEnumerator ChangeColorCoroutine(ushort id, [Color](http://docs.unity3d.com/ScriptReference/Color.html) color)

###### private IEnumerator RenameCoroutine(ushort id, string newName)

###### protected void OnSetTarget()

###### private ushort GetLineID()

###### public static string GetVehicleTypeIcon([TransportType](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportInfo.TransportType) type)

###### private static int GetValue(int value, int total)

###### protected void UpdateBindings()

###### public void OnDeleteLine()

