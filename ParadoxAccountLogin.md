# [ParadoxAccountLogin](https://github.com/cities-skylines/Assembly-CSharp/wiki/ParadoxAccountLogin)
**Base Class**: [ColossalFramework.UI.UICustomControl](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UICustomControl)  

## Fields
###### public ColossalFramework.UI.UIComponent[] m_TabFocusList

###### public float m_TimeToAppear

###### public float m_ShowHideTime

###### public [ColossalFramework.EasingType](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.EasingType) m_ShowEasingType

###### private [ParadoxAccountLogin.State](https://github.com/cities-skylines/Assembly-CSharp/wiki/ParadoxAccountLogin.State) m_State

###### private [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_HiddenPosition

###### private [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_CollapsedPosition

###### private [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_NormalPosition

###### private [ColossalFramework.SavedString](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedString) m_SavedUsername

###### private [ColossalFramework.SavedString](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedString) m_SavedPassword

###### private [ColossalFramework.SavedBool](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedBool) m_RememberMe

###### private [ColossalFramework.SavedBool](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedBool) m_LoginUsed

## Methods
###### private void OnLogout()

###### private void Awake()

###### private void OnDisable()

###### public void OnCaptionClick([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### public void Show()

###### public void Hide()

###### public void Collapse()

###### public void OnLogin()

###### public void OnCreate()

###### public void OnKeyDown([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIKeyEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

###### private void <Awake>m__CD([ColossalFramework.HTTP.Paradox.Account](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.HTTP.Paradox.Account) account, string unused)

###### private void <Show>m__CE(float val)

###### private void <Hide>m__CF(float val)

###### private void <Hide>m__D0()

###### private void <Collapse>m__D1(float val)

###### private void <Collapse>m__D2(float val)

###### private void <OnCreate>m__D5([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) c, int r)

