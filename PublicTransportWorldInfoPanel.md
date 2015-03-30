# [PublicTransportWorldInfoPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/PublicTransportWorldInfoPanel)
**Base Class**: [WorldInfoPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/WorldInfoPanel)  

## Fields
###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_ChildColor

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_TeenColor

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_YoungColor

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_AdultColor

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_SeniorColor

###### private [ColossalFramework.UI.UIRadialChart](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIRadialChart) m_AgeChart

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_ChildLegend

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_TeenLegend

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_YoungLegend

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_AdultLegend

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_SeniorLegend

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_VehicleType

###### private [ColossalFramework.UI.UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_NameField

###### private [ColossalFramework.UI.UIColorField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIColorField) m_ColorField

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_Passengers

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_VehicleAmount

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_Type

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_TripSaved

###### private static string[] sLineType

## Methods
###### protected void Start()

###### private void IconChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, string text)

###### private void OnRename([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, string text)

###### private void OnColorChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color)

###### private System.Collections.IEnumerator ChangeColorCoroutine(ushort id, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color)

###### private System.Collections.IEnumerator RenameCoroutine(ushort id, string newName)

###### protected void OnSetTarget()

###### private ushort GetLineID()

###### public static string GetVehicleTypeIcon([TransportInfo.TransportType](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportInfo.TransportType) type)

###### private static int GetValue(int value, int total)

###### protected void UpdateBindings()

###### public void OnDeleteLine()

