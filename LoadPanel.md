# [LoadPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadPanel)
**Base Class**: LoadSavePanelBase<[SaveGameMetaData](https://github.com/cities-skylines/Assembly-CSharp/wiki/SaveGameMetaData)>  

## Fields
###### public string m_forceEnvironment

###### private [ColossalFramework.UI.UIListBox](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIListBox) m_SaveList

###### private [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_LoadButton

###### private [ColossalFramework.UI.UITextureSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureSprite) m_SnapShotSprite

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_CityName

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_AchNope

###### private static string m_LastSaveName

## Methods
###### protected void Awake()

###### private void ClearInfo()

###### private void OnListingSelectionChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int sel)

###### private void OnVisibilityChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### private void OnResolutionChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) previousResolution, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) currentResolution)

###### private void OnEnterFocus([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIFocusEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIFocusEventParameter) p)

###### public void OnKeyDown([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIKeyEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

###### private void OnItemDoubleClick([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int sel)

###### protected void Refresh()

###### public void QuickLoad()

###### public void OnLoad()

