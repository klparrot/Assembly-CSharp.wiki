# public class [AssetImporterAssetType](https://github.com/cities-skylines/Assembly-CSharp/wiki/AssetImporterAssetType)
**Base Class**: [AssetImporterPanelBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/AssetImporterPanelBase)  

## Fields
###### public [AudioClip](http://docs.unity3d.com/ScriptReference/AudioClip.html) m_SelectionSound

###### public [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) m_EmptyIntersection

###### public [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) m_EmptyPark

###### protected [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_Selected

###### private [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_ContinueButton

###### public [PropInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo) m_PropPrefabTemplate

###### public [TreeInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeInfo) m_TreePrefabTemplate

## Methods
###### public void Reset()

###### private void Awake()

###### private void OnVisibilityChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### public void OnClick([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnLostFocus([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIFocusEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIFocusEventParameter) p)

###### private void ShowSelection()

###### protected void OnMouseUp([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnKeyDown([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIKeyEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

###### private void SetupPrefab([BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info, [Availability](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Availability) availability)

###### private void OnContinue([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

