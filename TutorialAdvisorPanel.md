# public class [TutorialAdvisorPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/TutorialAdvisorPanel)
**Base Class**: [UICustomControl](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UICustomControl)  

## Fields
###### public [AudioClip](http://docs.unity3d.com/ScriptReference/AudioClip.html) m_NotificationSound

###### public [Transform](http://docs.unity3d.com/ScriptReference/Transform.html) m_LocationHelperOthers

###### public [Transform](http://docs.unity3d.com/ScriptReference/Transform.html) m_LocationHelper169

###### public float m_ShowHideTime

###### private string m_DefaultMessage

###### protected [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_TSBar

###### protected [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_TSContainer

###### private float m_LastShown

###### private float m_Timeout

###### private bool m_IsClosing

###### private bool m_IsFadingOut

###### private [UIMultiStateButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMultiStateButton) m_Trigger

###### private [BindPropertyByKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.DataBinding.BindPropertyByKey) m_Bindings

###### private [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_StartSize

###### private [UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_Sprite

###### private static [TutorialAdvisorPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/TutorialAdvisorPanel) sInstance

## Properties
###### public bool isVisible { get; }

###### public static [TutorialAdvisorPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/TutorialAdvisorPanel) instance { get; }

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) desiredPosition { get; }

###### private [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) desiredSize { get; }

###### public bool isOpen { get; }

## Methods
###### public static string GetSpriteName(string name)

###### private void OnLevelLoaded([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### private void OnEnable()

###### private void OnDisable()

###### private void Awake()

###### private void OnDestroy()

###### private void Start()

###### private void OnResolutionChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) previousResolution, [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) currentResolution)

###### public void SetBindings(string info)

###### public [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) Show()

###### public void ShowWelcome()

###### public [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) Refresh(string info)

###### public [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) Show(string info, float timeout)

###### public [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) Show(string info, float timeout, bool dontUpdate, bool hasAudio)

###### public [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) Hide()

###### public void OnClose()

###### public void SetTimeout(float timeout)

###### public void OnMouseHover([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void LateUpdate()

###### private void OnKeyDown([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIKeyEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

