# public class [PauseMenu](https://github.com/cities-skylines/Assembly-CSharp/wiki/PauseMenu)
**Base Class**: [MenuPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/MenuPanel)  

## Fields
###### public List\<string\> m_InGameMenuItems

###### public List\<string\> m_InMapEditorMenuItems

###### public List\<string\> m_DecorationEditorMenuItems

###### private [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_MenuContainerPanel

###### private [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_SaveAssetButton

###### public [GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) m_MenuItemPrefab

###### public [GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) m_MenuItemSeparatorPrefab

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

