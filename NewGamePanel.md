# [NewGamePanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/NewGamePanel)
**Base Class**: LoadSavePanelBase<[MapMetaData](https://github.com/cities-skylines/Assembly-CSharp/wiki/MapMetaData)>  

## Fields
###### public [CityNameGroups](https://github.com/cities-skylines/Assembly-CSharp/wiki/CityNameGroups) m_CityNameGroups

###### public bool m_Virgin

###### public float m_OilExponent

###### public float m_OreExponent

###### public float m_ForestryExponent

###### public float m_FarmingExponent

###### public float m_WaterExponent

###### public float m_InterpolationTime

###### public [ColossalFramework.EasingType](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.EasingType) m_InterpolationEasingType

###### public ColossalFramework.UI.UIComponent[] m_TabFocusList

###### private [ColossalFramework.UI.UIListBox](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIListBox) m_FileList

###### private [ColossalFramework.UI.UITextureSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureSprite) m_SnapShot

###### private [ColossalFramework.UI.UIProgressBar](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIProgressBar) m_OilResources

###### private [ColossalFramework.UI.UIProgressBar](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIProgressBar) m_OreResources

###### private [ColossalFramework.UI.UIProgressBar](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIProgressBar) m_ForestryResources

###### private [ColossalFramework.UI.UIProgressBar](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIProgressBar) m_FertilityResources

###### private [ColossalFramework.UI.UIProgressBar](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIProgressBar) m_WaterResources

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_OilNoResources

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_OreNoResources

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_ForestryNoResources

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_FertilityNoResources

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_WaterNoResources

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_Highway

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_NoHighway

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_InHighway

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_OutHighway

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_Train

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_NoTrain

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_InTrain

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_OutTrain

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_Ship

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_NoShip

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_InShip

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_OutShip

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_Plane

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_NoPlane

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_InPlane

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_OutPlane

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_BuildableArea

###### private [ColossalFramework.UI.UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_MapName

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_Author

## Methods
###### protected void Awake()

###### private string GenerateMapName(string environment)

###### private string ResolveName(string str)

###### private void OnMapSelectionChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int sel)

###### private void OnDestroy()

###### private void OnItemDoubleClick([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int sel)

###### private void OnResolutionChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) previousResolution, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) currentResolution)

###### private void OnEnterFocus([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIFocusEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIFocusEventParameter) p)

###### private void OnVisibilityChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### protected void Refresh()

###### public void OnStartNewGame()

###### public void OnKeyDown([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIKeyEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

###### private void <Awake>m__B6([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) c, string t)

###### private void <OnMapSelectionChanged>m__B7(float val)

###### private void <OnMapSelectionChanged>m__B8(float val)

###### private void <OnMapSelectionChanged>m__B9(float val)

###### private void <OnMapSelectionChanged>m__BA(float val)

###### private void <OnMapSelectionChanged>m__BB(float val)

