# public class [LoadAssetPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadAssetPanel)
**Base Class**: [LoadSavePanelBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadSavePanelBase`1)\<[CustomAssetMetaData](https://github.com/cities-skylines/Assembly-CSharp/wiki/CustomAssetMetaData)\>  

## Fields
###### public string m_forceEnvironment

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_MapName

###### private [UITextureSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureSprite) m_SnapShot

###### private [UIListBox](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIListBox) m_SaveList

###### private [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_LoadButton

###### private static string m_LastSaveName

## Properties
###### private bool willClose { get; }

## Methods
###### protected void Awake()

###### private void OnListingSelectionChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int sel)

###### private void OnVisibilityChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### private void OnResolutionChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) previousResolution, [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) currentResolution)

###### private void OnEnterFocus([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIFocusEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIFocusEventParameter) p)

###### public void OnKeyDown([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIKeyEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

###### private void OnItemDoubleClick([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int sel)

###### protected void Refresh()

###### public void OnClosed()

###### public void OnLoad()

