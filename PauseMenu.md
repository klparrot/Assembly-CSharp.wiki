# [PauseMenu](https://github.com/cities-skylines/Assembly-CSharp/wiki/PauseMenu)
**Base Class**: [MenuPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/MenuPanel)  

## Fields
###### public System.Collections.Generic.List<string> m_InGameMenuItems

###### public System.Collections.Generic.List<string> m_InMapEditorMenuItems

###### public System.Collections.Generic.List<string> m_DecorationEditorMenuItems

###### private [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_MenuContainerPanel

###### private [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_SaveAssetButton

###### public [UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) m_MenuItemPrefab

###### public [UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) m_MenuItemSeparatorPrefab

###### private static System.Action <>f__am$cache7

###### private static System.Action <>f__am$cache8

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

###### public void OnVisibilityChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### public void OnKeyDown([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIKeyEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

###### protected void OnClick([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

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

###### private void <LoadAsset>m__D9([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int ret)

###### private void <NewAsset>m__DA([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int ret)

###### private void <SaveAsset>m__DB([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int ret)

###### private void <LoadGame>m__DC([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int ret)

###### private void <SaveGame>m__DD([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int ret)

###### private void <NewMap>m__DE([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int ret)

###### private void <LoadMap>m__DF([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int ret)

###### private void <SaveMap>m__E0([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int ret)

###### private void <Quit>m__E1([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int ret)

###### private void <NewMap>m__E2([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp2, int ret2)

