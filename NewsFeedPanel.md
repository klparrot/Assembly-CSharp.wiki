# [NewsFeedPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/NewsFeedPanel)
**Base Class**: [ColossalFramework.UI.UICustomControl](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UICustomControl)  

## Fields
###### private [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_Prev

###### private [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_Next

###### private [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_Link

###### private [ColossalFramework.UI.UIUriSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIUriSprite) m_Image

###### private [ColossalFramework.HTTP.Paradox.Feed](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.HTTP.Paradox.Feed) m_Feed

###### private int m_CurrentFeedIndex

## Methods
###### private void Awake()

###### private void OnFeedPrev([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnFeedNext([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnFeedClicked([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void SetFeed(int index)

###### private void RefreshFeed()

###### private void <SetFeed>m__BC([ColossalFramework.HTTP.Request](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.HTTP.Request) request)

###### private void <RefreshFeed>m__BD([ColossalFramework.HTTP.Request](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.HTTP.Request) request)

