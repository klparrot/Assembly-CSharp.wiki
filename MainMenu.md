# [MainMenu](https://github.com/cities-skylines/Assembly-CSharp/wiki/MainMenu)
**Base Class**: [MenuPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/MenuPanel)  

## Fields
###### private [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_ContinueButton

###### private [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_NewGameButton

###### private [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_LoadGameButton

###### public [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_ToolsMenu

###### public List\<string\> m_MenuItems

###### public [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_MenuContainer

###### public [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_CreditsScroller

###### public [ParadoxAccountLogin](https://github.com/cities-skylines/Assembly-CSharp/wiki/ParadoxAccountLogin) m_ParadoxPanel

###### public [UITextureSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureSprite) m_BackgroundImage

###### private [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_MenuPanel

###### private [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_NewsFeedPanel

###### private [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_WorkshopPanel

###### private bool m_ParadoxPanelWasVisibleBeforeCredits

###### public static [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_CurrentlyActiveMenu

###### public static [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_MainMenu

###### private const string kMainMenuButtonTemplate = MainMenuButtonTemplate

## Methods
###### protected void Awake()

###### public static void SetFocus()

###### private void OnDestroy()

###### private void OnPackagesChanged()

###### private void OnEnable()

###### private void OnDisable()

###### public void OnVisibilityChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### private void OnLocaleChanged()

###### private void Refresh(bool firstTime)

###### protected void OnClick([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void Continue()

###### public void OnKeyDown([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIKeyEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

###### private void Exit()

###### private void NewGame()

###### private void LoadGame()

###### private void Options()

###### private void ContentManager()

###### public void ModsManager()

###### public void OnStoreClick()

###### protected void Tools()

###### public void CreditsEnded()

###### private void Credits()

###### private void OnNewGamePanelClosed([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp)

###### private void OnOptionPanelClosed([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp)

###### public void OnLoadPanelClosed([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int ret)

###### private void <Exit>m__B2([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int ret)

