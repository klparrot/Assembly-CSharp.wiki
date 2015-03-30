# [ExportHeightmapPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/ExportHeightmapPanel)
**Base Class**: [HeightmapPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/HeightmapPanel)  

## Fields
###### public float m_SafeMargin

###### public float m_ShowHideTime

###### public [ColossalFramework.EasingType](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.EasingType) m_ShowEasingType

###### public [ColossalFramework.EasingType](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.EasingType) m_HideEasingType

###### public float m_RotationSpeed

###### private [ColossalFramework.UI.UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_FormatDropdown

###### private [ColossalFramework.UI.UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_PrecisionDropdown

###### private [ColossalFramework.UI.UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_FileName

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_LoadingLabel

###### private [ColossalFramework.UI.UIListBox](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIListBox) m_FileList

###### private [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_ExportButton

###### private [ColossalFramework.UI.UITextureSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureSprite) m_PreviewSprite

###### private [UnityEngine.Transform](http://docs.unity3d.com/ScriptReference/Transform.html) m_LoadingProgress

###### private byte[] m_CurrentHeightmap

###### private ColossalFramework.IO.FileSystemReporter[] m_FileSystemReporter

###### private static string[] m_Extensions

## Methods
###### public void OpenFolder()

###### private void OnDestroy()

###### private void OnFileListVisibilityChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### private void Refresh(object sender, [ColossalFramework.IO.ReporterEventArgs](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.ReporterEventArgs) e)

###### private void Awake()

###### private void Start()

###### private void CreateHeightmapFromTerrain()

###### private System.Collections.Generic.IEnumerator<byte[]> GetTerrainHeights()

###### private System.Collections.IEnumerator ReadHeightmap()

###### private void OnVisibilityChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### public void Show()

###### public void Hide()

###### private void Refresh()

###### private void AssignPreview()

###### public void OnHeightmapSelectionChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int index)

###### private void Update()

###### private string GetExtension()

###### private [ColossalFramework.Importers.Image.BufferFileFormat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Importers.Image.BufferFileFormat) GetExtensionFormat()

###### private [UnityEngine.TextureFormat](http://docs.unity3d.com/ScriptReference/TextureFormat.html) GetExportFormat()

###### private void SaveHeightmap(string filePath)

###### public void OnApply()

###### private void <Refresh>m__116()

###### private void <Show>m__117(float val)

###### private void <Hide>m__118(float val)

###### private void <Hide>m__119()

###### private void <AssignPreview>m__11A(float val)

