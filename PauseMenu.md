# [PauseMenu](https://github.com/cities-skylines/Assembly-CSharp/wiki/PauseMenu)
**Base Class**: [MenuPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/MenuPanel)  

## Fields
###### public List\<string\> m_InGameMenuItems

###### public List\<string\> m_InMapEditorMenuItems

###### public List\<string\> m_DecorationEditorMenuItems

###### private [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_MenuContainerPanel

###### private [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_SaveAssetButton

###### public GameObject m_MenuItemPrefab

###### public GameObject m_MenuItemSeparatorPrefab

###### private static Action <>f__am$cache7

###### private static Action <>f__am$cache8

###### private const string kPauseMenuButtonTemplate = PauseMenuButtonTemplate

###### private const string kPauseMenuSeparatorTemplate = PauseMenuSeparatorTemplate

## Methods
###### protected void Awake()

###### protected void Initialize()

###### private void OnEnable()

###### private void OnDisable()

###### private void OnLocaleChanged()

###### private void Refresh()

###### public void Update()

###### public void OnVisibilityChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### public void OnKeyDown([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIKeyEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

###### protected void OnClick([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void Resume()

###### private void LoadAsset()

###### private void NewAsset()

###### private void SaveAsset()

###### private void LoadGame()

###### private void SaveGame()

###### private void Statistics()

###### private void NewMap()

###### private void LoadMap()

###### private void SaveMap()

###### private void Options()

###### private void Quit()

###### private static void <OnVisibilityChanged>m__D7()

###### private static void <OnVisibilityChanged>m__D8()

###### private void <LoadAsset>m__D9([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int ret)

###### private void <NewAsset>m__DA([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int ret)

###### private void <SaveAsset>m__DB([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int ret)

###### private void <LoadGame>m__DC([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int ret)

###### private void <SaveGame>m__DD([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int ret)

###### private void <NewMap>m__DE([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int ret)

###### private void <LoadMap>m__DF([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int ret)

###### private void <SaveMap>m__E0([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int ret)

###### private void <Quit>m__E1([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int ret)

###### private void <NewMap>m__E2([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp2, int ret2)

