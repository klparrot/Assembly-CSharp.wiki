# public abstract class [BuildingWorldInfoPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingWorldInfoPanel)
**Base Class**: [WorldInfoPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/WorldInfoPanel)  

## Fields
###### private [UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_NameField

###### private [UIPanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIPanel) m_IconsContainer

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_AllGood

###### public [Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_NoProblemoColor

###### public [Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_ProblemoBizarroNormalColor

###### public [Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_ProblemoBizarroMajorColor

###### public [Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_ProblemoBizarroFatalColor

###### private float m_Time

###### private float m_IconWidth

###### private static string kProblemIconTemplate

###### private static [PositionData`1[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.PositionData`1) kNotificationsNormal

###### private static [PositionData`1[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.PositionData`1) kNotificationsMajor

###### private static [PositionData`1[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.PositionData`1) kNotificationsFatal

###### private static [PositionData`1[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.PositionData`1) kNotifications

## Properties
###### public string buildingName { get; }

## Constructors
###### static BuildingWorldInfoPanel()

## Methods
###### protected void Start()

###### private void InitializeIcons()

###### protected void OnSetTarget()

###### private void OnRename([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, string text)

###### private IEnumerator SetName(string newName)

###### private string GetName()

###### protected string GetInfoString(string type, int value)

###### private void UpdateNotification(int i, string spriteName, string tooltip)

###### protected void UpdateBindings()

