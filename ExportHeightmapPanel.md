# public class [ExportHeightmapPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/ExportHeightmapPanel)
**Base Class**: [HeightmapPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/HeightmapPanel)  

## Fields
###### public float m_SafeMargin

###### public float m_ShowHideTime

###### public [EasingType](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.EasingType) m_ShowEasingType

###### public [EasingType](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.EasingType) m_HideEasingType

###### public float m_RotationSpeed

###### private [UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_FormatDropdown

###### private [UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_PrecisionDropdown

###### private [UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_FileName

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_LoadingLabel

###### private [UIListBox](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIListBox) m_FileList

###### private [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_ExportButton

###### private [UITextureSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureSprite) m_PreviewSprite

###### private [Transform](http://docs.unity3d.com/ScriptReference/Transform.html) m_LoadingProgress

###### private byte[] m_CurrentHeightmap

###### private [FileSystemReporter[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.FileSystemReporter) m_FileSystemReporter

###### private static string[] m_Extensions

## Constructors
###### static ExportHeightmapPanel()

## Methods
###### public void OpenFolder()

###### private void OnDestroy()

###### private void OnFileListVisibilityChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### private void Refresh(object sender, [ReporterEventArgs](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.ReporterEventArgs) e)

###### private void Awake()

###### private void Start()

###### private void CreateHeightmapFromTerrain()

###### private IEnumerator\<byte[]\> GetTerrainHeights()

###### private IEnumerator ReadHeightmap()

###### private void OnVisibilityChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### public void Show()

###### public void Hide()

###### private void Refresh()

###### private void AssignPreview()

###### public void OnHeightmapSelectionChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int index)

###### private void Update()

###### private string GetExtension()

###### private [BufferFileFormat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Importers.Image.BufferFileFormat) GetExtensionFormat()

###### private [TextureFormat](http://docs.unity3d.com/ScriptReference/TextureFormat.html) GetExportFormat()

###### private void SaveHeightmap(string filePath)

###### public void OnApply()

