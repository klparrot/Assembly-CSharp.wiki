# [AssetImporterAssetTemplate](https://github.com/cities-skylines/Assembly-CSharp/wiki/AssetImporterAssetTemplate)
**Base Class**: [AssetImporterPanelBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/AssetImporterPanelBase)  

## Fields
###### public [UnityEngine.AudioClip](http://docs.unity3d.com/ScriptReference/AudioClip.html) m_SelectionSound

###### public float m_RotationSpeed

###### private [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_ContinueButton

###### private [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_BackButton

###### private [ColossalFramework.UI.UITabstrip](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITabstrip) m_Groups

###### private [ColossalFramework.UI.UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_LoadingProgress

###### private [ColossalFramework.UI.UICheckBox](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UICheckBox) m_UseExistingDecoration

###### protected [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_Selected

###### protected [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) m_SelectedPrefabInfo

###### protected [AssetImporterAssetTemplate.TemplateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/AssetImporterAssetTemplate.TemplateMode) m_TemplateMode

###### private bool m_Initialized

###### private static string kImporterItemTemplate

###### private static string kImporterContainerTemplate

###### private static string kImporterGroupTemplate

###### private static string kImporterGroupSeparatorTemplate

###### private static ColossalFramework.PositionData`1[ItemClass.Service][] kServices

## Properties
###### [AssetImporterAssetTemplate.TemplateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/AssetImporterAssetTemplate.TemplateMode) templateMode { public get; set; }

###### public bool hasPreview { get; }

###### [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) selectedPrefabInfo { public get; set; }

###### public bool loadExistingDecoration { get; }

## Methods
###### public void Reset()

###### private void Awake()

###### private void OnContinue([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnBack([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### public void RefreshWithFilter([AssetImporterAssetTemplate.Filter](https://github.com/cities-skylines/Assembly-CSharp/wiki/AssetImporterAssetTemplate.Filter) filter)

###### private bool IsZoningService([ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, out ItemClass.SubService[] subServices)

###### protected int ItemsSort([VehicleInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo) a, [VehicleInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo) b)

###### protected int ItemsSort([BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) a, [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) b)

###### public void CleanPanel()

###### private void UpdateProgress()

###### private void Update()

###### private void OnVisibilityChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### public System.Collections.IEnumerator RefreshVehiclesCoroutine()

###### public System.Collections.IEnumerator RefreshBuildingsCoroutine()

###### public void RefreshBuildings()

###### public void OnClick([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnLostFocus([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIFocusEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIFocusEventParameter) p)

###### private void ShowSelection()

###### protected void OnMouseUp([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnKeyDown([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIKeyEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

