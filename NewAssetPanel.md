# public class [NewAssetPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/NewAssetPanel)
**Base Class**: [LoadSavePanelBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadSavePanelBase`1)\<[SystemMapMetaData](https://github.com/cities-skylines/Assembly-CSharp/wiki/SystemMapMetaData)\>  

## Fields
###### public float m_InterpSpeed

###### public [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_MinSize

###### public [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_MaxSize

###### private [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_Create

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_ThemeName

###### private [UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_Container

###### private [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_Previous

###### private [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_Next

###### private int m_SelectedIndex

###### private [UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) m_Mode

###### private const string kSnapShot = SnapShotAsset

## Properties
###### public int selectedIndex { get; set; }

## Methods
###### public void SetMode([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### public void ForceSelectedIndex(int index)

###### private float CalculatePosition(int index)

###### protected void Awake()

###### private void OnResolutionChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) previousResolution, [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) currentResolution)

###### private void OnVisibilityChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### public void OnSelectNext([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### public void OnSelectPrevious([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void SelectPrevious()

###### private void SelectNext()

###### public void OnKeyDown([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIKeyEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

###### protected void Refresh()

###### public void OnCreate()

