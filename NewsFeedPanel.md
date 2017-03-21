# public class [NewsFeedPanel](https://github.com/klparrot/Assembly-CSharp/wiki/NewsFeedPanel)
**Base Class**: [UICustomControl](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.UI.UICustomControl)  

## Fields
###### private [UIButton](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_Prev

###### private [UIButton](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_Next

###### private [UIButton](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_Link

###### private [UIUriSprite](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.UI.UIUriSprite) m_Image

###### private [Feed](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.HTTP.Paradox.Feed) m_Feed

###### private int m_CurrentFeedIndex

## Methods
###### private void Awake()

###### private void OnFeedPrev([UIComponent](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnFeedNext([UIComponent](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnFeedClicked([UIComponent](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void SetFeed(int index)

###### private void RefreshFeed()

