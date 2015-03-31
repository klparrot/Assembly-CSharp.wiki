# public class [LoadPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadPanel)
**Base Class**: [LoadSavePanelBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadSavePanelBase`1)\<[SaveGameMetaData](https://github.com/cities-skylines/Assembly-CSharp/wiki/SaveGameMetaData)\>  

## Fields
###### public string m_forceEnvironment

###### private [UIListBox](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIListBox) m_SaveList

###### private [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_LoadButton

###### private [UITextureSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureSprite) m_SnapShotSprite

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_CityName

###### private [UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_AchNope

###### private static string m_LastSaveName

## Methods
###### protected void Awake()

###### private void ClearInfo()

###### private void OnListingSelectionChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int sel)

###### private void OnVisibilityChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### private void OnResolutionChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) previousResolution, [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) currentResolution)

###### private void OnEnterFocus([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIFocusEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIFocusEventParameter) p)

###### public void OnKeyDown([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIKeyEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

###### private void OnItemDoubleClick([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int sel)

###### protected void Refresh()

###### public void QuickLoad()

###### public void OnLoad()

