# [AssetImporterWizard](https://github.com/cities-skylines/Assembly-CSharp/wiki/AssetImporterWizard)
**Base Class**: [ToolsModifierControl](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolsModifierControl)  

## Fields
###### protected [AssetImporterAssetType](https://github.com/cities-skylines/Assembly-CSharp/wiki/AssetImporterAssetType) m_AssetTypePanel

###### protected [AssetImporterAssetTemplate](https://github.com/cities-skylines/Assembly-CSharp/wiki/AssetImporterAssetTemplate) m_AssetTemplatePanel

###### protected [AssetImporterAssetImport](https://github.com/cities-skylines/Assembly-CSharp/wiki/AssetImporterAssetImport) m_AssetImportPanel

###### private System.Collections.Generic.List<int> m_LastActiveIndexes

###### private [ColossalFramework.UI.UITabContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITabContainer) m_WizardContainer

## Properties
###### public [AssetImporterAssetType](https://github.com/cities-skylines/Assembly-CSharp/wiki/AssetImporterAssetType) assetTypePanel { get; }

###### public [AssetImporterAssetTemplate](https://github.com/cities-skylines/Assembly-CSharp/wiki/AssetImporterAssetTemplate) assetTemplatePanel { get; }

###### public [AssetImporterAssetImport](https://github.com/cities-skylines/Assembly-CSharp/wiki/AssetImporterAssetImport) assetImportPanel { get; }

###### private bool willClose { get; }

## Methods
###### private void Awake()

###### public void Complete()

###### public void GoTo([AssetImporterPanelBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/AssetImporterPanelBase) panel)

###### public void GoBack()

###### public void Reset()

###### private void Start()

###### private void OnVisibilityChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### private void OnResolutionChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) previousResolution, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) currentResolution)

###### private void OnKeyDown([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIKeyEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

###### public void OnClose()

###### private void BackToMainMenu()

