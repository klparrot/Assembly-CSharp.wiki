# [CreditsScroller](https://github.com/cities-skylines/Assembly-CSharp/wiki/CreditsScroller)
**Base Class**: [ColossalFramework.UI.UICustomControl](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UICustomControl)  

## Fields
###### public [MainMenu](https://github.com/cities-skylines/Assembly-CSharp/wiki/MainMenu) m_MainMenu

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_BackgroundColor

###### public float m_ScrollSpeed

###### public float m_StartPos

###### public float m_MenuFadeoutTime

###### public float m_CreditsFadeinTime

###### public float m_MenuFadeinTime

###### public float m_CreditsFadeoutTime

###### private float m_OriginalScrollSpeed

###### private bool m_Scrolling

###### private [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_LastItem

###### private float m_LastTime

###### private [ColossalFramework.UI.UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_Panel

###### private float m_CurrentScrollPos

###### public int m_DefaultSpaceHeight

###### public [CreditsScroller.TagInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/CreditsScroller.TagInfo) m_DefaultTag

###### public CreditsScroller.TagInfo[] m_Tags

###### private float m_CurrentYPosition

## Methods
###### private void Start()

###### private void OnEnable()

###### private void OnDisable()

###### private void RequestCharacterInfo()

###### private void LateUpdate()

###### private void OnVisibilityChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### public void StopScrolling()

###### public void StartScrolling()

###### public void OnMouseDown([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) component, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### public void OnKeyDown([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIKeyEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

###### private [CreditsScroller.TagInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/CreditsScroller.TagInfo) GetTagInfo(string tagName)

###### private [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) AddImage([CreditsScroller.TagInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/CreditsScroller.TagInfo) tagInfo, string content)

###### private [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) AddText([CreditsScroller.TagInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/CreditsScroller.TagInfo) tagInfo, string content)

###### private void AddSpace([CreditsScroller.TagInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/CreditsScroller.TagInfo) tagInfo)

###### private void InitTexts()

###### private void <StopScrolling>m__60(float val)

###### private void <StopScrolling>m__61()

###### private void <StartScrolling>m__62(float val)

###### private void <OnKeyDown>m__63(float val)

###### private void <OnKeyDown>m__64(float val)

###### private void <OnKeyDown>m__65(float val)

