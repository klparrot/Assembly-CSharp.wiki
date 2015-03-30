# [TutorialAdvisorPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/TutorialAdvisorPanel)
**Base Class**: [ColossalFramework.UI.UICustomControl](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UICustomControl)  

## Fields
###### public [UnityEngine.AudioClip](http://docs.unity3d.com/ScriptReference/AudioClip.html) m_NotificationSound

###### public [UnityEngine.Transform](http://docs.unity3d.com/ScriptReference/Transform.html) m_LocationHelperOthers

###### public [UnityEngine.Transform](http://docs.unity3d.com/ScriptReference/Transform.html) m_LocationHelper169

###### public float m_ShowHideTime

###### private string m_DefaultMessage

###### protected [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_TSBar

###### protected [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_TSContainer

###### private float m_LastShown

###### private float m_Timeout

###### private bool m_IsClosing

###### private bool m_IsFadingOut

###### private [ColossalFramework.UI.UIMultiStateButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMultiStateButton) m_Trigger

###### private [ColossalFramework.DataBinding.BindPropertyByKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.DataBinding.BindPropertyByKey) m_Bindings

###### private [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_StartSize

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_Sprite

###### private static [TutorialAdvisorPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/TutorialAdvisorPanel) sInstance

## Properties
###### public bool isVisible { get; }

###### public static [TutorialAdvisorPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/TutorialAdvisorPanel) instance { get; }

###### private [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) desiredPosition { get; }

###### private [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) desiredSize { get; }

###### public bool isOpen { get; }

## Methods
###### public static string GetSpriteName(string name)

###### private void OnLevelLoaded([SimulationManager.UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### private void OnEnable()

###### private void OnDisable()

###### private void Awake()

###### private void OnDestroy()

###### private void Start()

###### private void OnResolutionChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) previousResolution, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) currentResolution)

###### public void SetBindings(string info)

###### public [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) Show()

###### public void ShowWelcome()

###### public [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) Refresh(string info)

###### public [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) Show(string info, float timeout)

###### public [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) Show(string info, float timeout, bool dontUpdate, bool hasAudio)

###### public [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) Hide()

###### public void OnClose()

###### public void SetTimeout(float timeout)

###### public void OnMouseHover([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void LateUpdate()

###### private void OnKeyDown([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIKeyEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

###### private void <Show>m__8D(float val)

###### private void <Hide>m__8E(float val)

###### private void <Hide>m__8F()

###### private void <OnMouseHover>m__90(float val)

