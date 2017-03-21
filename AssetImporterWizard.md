# public class [AssetImporterWizard](https://github.com/klparrot/Assembly-CSharp/wiki/AssetImporterWizard)
**Base Class**: [ToolsModifierControl](https://github.com/klparrot/Assembly-CSharp/wiki/ToolsModifierControl)  

## Fields
###### protected [AssetImporterAssetType](https://github.com/klparrot/Assembly-CSharp/wiki/AssetImporterAssetType) m_AssetTypePanel

###### protected [AssetImporterAssetTemplate](https://github.com/klparrot/Assembly-CSharp/wiki/AssetImporterAssetTemplate) m_AssetTemplatePanel

###### protected [AssetImporterAssetImport](https://github.com/klparrot/Assembly-CSharp/wiki/AssetImporterAssetImport) m_AssetImportPanel

###### private List\<int\> m_LastActiveIndexes

###### private [UITabContainer](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.UI.UITabContainer) m_WizardContainer

## Properties
###### public [AssetImporterAssetType](https://github.com/klparrot/Assembly-CSharp/wiki/AssetImporterAssetType) assetTypePanel { get; }

###### public [AssetImporterAssetTemplate](https://github.com/klparrot/Assembly-CSharp/wiki/AssetImporterAssetTemplate) assetTemplatePanel { get; }

###### public [AssetImporterAssetImport](https://github.com/klparrot/Assembly-CSharp/wiki/AssetImporterAssetImport) assetImportPanel { get; }

###### private bool willClose { get; }

## Methods
###### private void Awake()

###### public void Complete()

###### public void GoTo([AssetImporterPanelBase](https://github.com/klparrot/Assembly-CSharp/wiki/AssetImporterPanelBase) panel)

###### public void GoBack()

###### public void Reset()

###### private void Start()

###### private void OnVisibilityChanged([UIComponent](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### private void OnResolutionChanged([UIComponent](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) previousResolution, [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) currentResolution)

###### private void OnKeyDown([UIComponent](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIKeyEventParameter](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

###### public void OnClose()

###### private void BackToMainMenu()

