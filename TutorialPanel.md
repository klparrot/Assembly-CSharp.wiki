# [TutorialPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/TutorialPanel)
**Base Class**: [ColossalFramework.UI.UICustomControl](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UICustomControl)  

## Fields
###### public [UnityEngine.AudioClip](http://docs.unity3d.com/ScriptReference/AudioClip.html) m_NotificationSound

###### public float m_BlinkingTimeScale

###### public float m_BottomMargin

###### private [IUITag](https://github.com/cities-skylines/Assembly-CSharp/wiki/IUITag) m_Tag

###### private float m_LastShown

###### private float m_Timeout

###### private bool m_IsClosing

###### private bool m_IsFadingOut

###### private string m_TagString

###### private bool m_IsBlinking

###### private [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_HighLight

###### private [ColossalFramework.UI.UISlicedSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISlicedSprite) m_BackgroundSprite

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_Text

###### private static [TutorialPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/TutorialPanel) sInstance

###### private static System.Action <>f__am$cacheE

## Properties
###### public static [TutorialPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/TutorialPanel) instance { get; }

###### public bool isVisible { get; }

## Methods
###### private void Awake()

###### public static [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) Show([IUITag](https://github.com/cities-skylines/Assembly-CSharp/wiki/IUITag) tag, string info)

###### private void OnDestroy()

###### private void AdjustPosition(bool locationLess, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position)

###### public static [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) Show([IUITag](https://github.com/cities-skylines/Assembly-CSharp/wiki/IUITag) tag, string info, float timeout)

###### private void AdjustHeight()

###### public static [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) Hide()

###### public void OnMouseHover([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void BlinkHighLight()

###### private void ShowHighLight([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) target)

###### private void HideHighLight()

###### public void OnClose()

###### public void SetTimeout(float timeout)

###### public static bool IsNull(object aObj)

###### private void LateUpdate()

###### private static void <Hide>m__93()

###### private void <OnMouseHover>m__94(float val)

###### private void <BlinkHighLight>m__95(float val)

###### private void <BlinkHighLight>m__96()

###### private void <BlinkHighLight>m__97(float val)

###### private void <BlinkHighLight>m__98()

