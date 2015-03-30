# public class [CreditsScroller](https://github.com/cities-skylines/Assembly-CSharp/wiki/CreditsScroller)
**Base Class**: [UICustomControl](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UICustomControl)  

## Fields
###### public [MainMenu](https://github.com/cities-skylines/Assembly-CSharp/wiki/MainMenu) m_MainMenu

###### public [Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_BackgroundColor

###### public float m_ScrollSpeed

###### public float m_StartPos

###### public float m_MenuFadeoutTime

###### public float m_CreditsFadeinTime

###### public float m_MenuFadeinTime

###### public float m_CreditsFadeoutTime

###### private float m_OriginalScrollSpeed

###### private bool m_Scrolling

###### private [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_LastItem

###### private float m_LastTime

###### private [UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_Panel

###### private float m_CurrentScrollPos

###### public int m_DefaultSpaceHeight

###### public [TagInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/CreditsScroller.TagInfo) m_DefaultTag

###### public [TagInfo[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/CreditsScroller.TagInfo) m_Tags

###### private float m_CurrentYPosition

## Methods
###### private void Start()

###### private void OnEnable()

###### private void OnDisable()

###### private void RequestCharacterInfo()

###### private void LateUpdate()

###### private void OnVisibilityChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### public void StopScrolling()

###### public void StartScrolling()

###### public void OnMouseDown([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) component, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### public void OnKeyDown([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIKeyEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

###### private [TagInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/CreditsScroller.TagInfo) GetTagInfo(string tagName)

###### private [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) AddImage([TagInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/CreditsScroller.TagInfo) tagInfo, string content)

###### private [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) AddText([TagInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/CreditsScroller.TagInfo) tagInfo, string content)

###### private void AddSpace([TagInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/CreditsScroller.TagInfo) tagInfo)

###### private void InitTexts()

