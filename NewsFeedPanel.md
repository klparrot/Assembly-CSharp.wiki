# [NewsFeedPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/NewsFeedPanel)
**Base Class**: [UICustomControl](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UICustomControl)  

## Fields
###### private [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_Prev

###### private [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_Next

###### private [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_Link

###### private [UIUriSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIUriSprite) m_Image

###### private [Feed](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.HTTP.Paradox.Feed) m_Feed

###### private int m_CurrentFeedIndex

## Methods
###### private void Awake()

###### private void OnFeedPrev([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnFeedNext([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnFeedClicked([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void SetFeed(int index)

###### private void RefreshFeed()

###### private void <SetFeed>m__BC([Request](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.HTTP.Request) request)

###### private void <RefreshFeed>m__BD([Request](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.HTTP.Request) request)

