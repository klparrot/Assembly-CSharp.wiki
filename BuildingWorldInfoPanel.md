# [BuildingWorldInfoPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingWorldInfoPanel)
**Base Class**: [WorldInfoPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/WorldInfoPanel)  

## Fields
###### private [ColossalFramework.UI.UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_NameField

###### private [ColossalFramework.UI.UIPanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIPanel) m_IconsContainer

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_AllGood

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_NoProblemoColor

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_ProblemoBizarroNormalColor

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_ProblemoBizarroMajorColor

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_ProblemoBizarroFatalColor

###### private float m_Time

###### private float m_IconWidth

###### private static string kProblemIconTemplate

###### private static ColossalFramework.PositionData`1[Notification.Problem][] kNotificationsNormal

###### private static ColossalFramework.PositionData`1[Notification.Problem][] kNotificationsMajor

###### private static ColossalFramework.PositionData`1[Notification.Problem][] kNotificationsFatal

###### private static ColossalFramework.PositionData`1[Notification.Problem][] kNotifications

## Properties
###### public string buildingName { get; }

## Methods
###### protected void Start()

###### private void InitializeIcons()

###### protected void OnSetTarget()

###### private void OnRename([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, string text)

###### private System.Collections.IEnumerator SetName(string newName)

###### private string GetName()

###### protected string GetInfoString(string type, int value)

###### private void UpdateNotification(int i, string spriteName, string tooltip)

###### protected void UpdateBindings()

