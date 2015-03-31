# public class [AssetImporterAssetTemplate](https://github.com/cities-skylines/Assembly-CSharp/wiki/AssetImporterAssetTemplate)
**Base Class**: [AssetImporterPanelBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/AssetImporterPanelBase)  

## Fields
###### public [AudioClip](http://docs.unity3d.com/ScriptReference/AudioClip.html) m_SelectionSound

###### public float m_RotationSpeed

###### private [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_ContinueButton

###### private [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_BackButton

###### private [UITabstrip](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITabstrip) m_Groups

###### private [UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_LoadingProgress

###### private [UICheckBox](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UICheckBox) m_UseExistingDecoration

###### protected [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_Selected

###### protected [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) m_SelectedPrefabInfo

###### protected [TemplateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/AssetImporterAssetTemplate.TemplateMode) m_TemplateMode

###### private bool m_Initialized

###### private static string kImporterItemTemplate

###### private static string kImporterContainerTemplate

###### private static string kImporterGroupTemplate

###### private static string kImporterGroupSeparatorTemplate

###### private static [PositionData`1[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.PositionData`1) kServices

## Properties
###### [TemplateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/AssetImporterAssetTemplate.TemplateMode) templateMode { public get; internal set; }

###### public bool hasPreview { get; }

###### [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) selectedPrefabInfo { public get; internal set; }

###### public bool loadExistingDecoration { get; }

## Constructors
###### static AssetImporterAssetTemplate()

## Methods
###### public void Reset()

###### private void Awake()

###### private void OnContinue([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnBack([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### public void RefreshWithFilter([Filter](https://github.com/cities-skylines/Assembly-CSharp/wiki/AssetImporterAssetTemplate.Filter) filter)

###### private bool IsZoningService([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, out [SubService[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subServices)

###### protected int ItemsSort([VehicleInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo) a, [VehicleInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo) b)

###### protected int ItemsSort([BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) a, [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) b)

###### public void CleanPanel()

###### private void UpdateProgress()

###### private void Update()

###### private void OnVisibilityChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### public IEnumerator RefreshVehiclesCoroutine()

###### public IEnumerator RefreshBuildingsCoroutine()

###### public void RefreshBuildings()

###### public void OnClick([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnLostFocus([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIFocusEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIFocusEventParameter) p)

###### private void ShowSelection()

###### protected void OnMouseUp([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnKeyDown([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIKeyEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

