# [WorldInfoPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/WorldInfoPanel)
**Base Class**: [ToolsModifierControl](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolsModifierControl)  

## Fields
###### private [ColossalFramework.UI.UIMultiStateButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMultiStateButton) m_LocationMarker

###### protected [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) m_InstanceID

###### public bool m_IsEmbbeded

###### protected [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_WorldMousePosition

###### protected bool m_Assigned

###### protected [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_FullscreenContainer

###### private [UnityEngine.Transform](http://docs.unity3d.com/ScriptReference/Transform.html) m_CameraTransform

###### private static System.Collections.Generic.IEnumerable<System.Type> m_WorldInfoPanels

###### private static [WorldInfoPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/WorldInfoPanel) m_LastVisibleInfoPanel

## Methods
###### protected bool IsResidentialZone([ItemClass.Zone](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Zone) zoneType)

###### protected bool IsIndustrialZone([ItemClass.Zone](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Zone) zoneType)

###### protected bool IsCommercialZone([ItemClass.Zone](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Zone) zoneType)

###### protected bool IsOfficeZone([ItemClass.Zone](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Zone) zoneType)

###### private static System.Collections.Generic.IEnumerable<System.Type> GetEnumerableOfType()

###### protected void Start()

###### private void OnLocationMarkerClicked([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### protected bool ShouldHide()

###### protected void OnVisibilityChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool isVisible)

###### public void OnCloseButton()

###### protected void HideOtherWorldInfos()

###### public static void HideAllWorldInfoPanels()

###### protected void OnHide()

###### public static bool AnyWorldInfoPanelOpen()

###### public static [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) GetCurrentInstanceID()

###### public static void ChangeInstanceID([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) oldID, [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) newID)

###### public static void Show([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldMousePosition, [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) instanceID)

###### public static void Hide()

###### public void ClearTarget()

###### public void Hide()

###### protected bool IsValidTarget()

###### protected void UpdateBindings()

###### void SetTarget([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id)

###### void SetTarget([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldMousePosition, [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id)

###### protected void OnSetTarget()

###### private void UpdatePosition()

###### private void LateUpdate()

###### private static bool <GetEnumerableOfType`1>m__A4(System.Type t)

