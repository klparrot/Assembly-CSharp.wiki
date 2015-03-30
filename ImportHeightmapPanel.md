# [ImportHeightmapPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImportHeightmapPanel)
**Base Class**: [HeightmapPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/HeightmapPanel)  

## Fields
###### public float m_SafeMargin

###### public float m_ShowHideTime

###### public [ColossalFramework.EasingType](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.EasingType) m_ShowEasingType

###### public [ColossalFramework.EasingType](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.EasingType) m_HideEasingType

###### private bool m_Rescaled

###### private byte[] m_LastHeightmap8

###### private byte[] m_LastHeightmap16

###### public float m_RotationSpeed

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_LoadingLabel

###### private [ColossalFramework.UI.UIListBox](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIListBox) m_FileList

###### private [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_ApplyButton

###### private [ColossalFramework.UI.UITextureSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureSprite) m_PreviewSprite

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_ErrorLabel

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_InfoLabel

###### private [UnityEngine.Transform](http://docs.unity3d.com/ScriptReference/Transform.html) m_LoadingProgress

###### private ColossalFramework.IO.FileSystemReporter[] m_FileSystemReporter

###### private static string[] m_Extensions

## Methods
###### public void OpenFolder()

###### private void OnDestroy()

###### private void OnVisibilityChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### private void OnFileListVisibilityChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### private void Refresh(object sender, [ColossalFramework.IO.ReporterEventArgs](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.ReporterEventArgs) e)

###### private void Awake()

###### private void Start()

###### public void Show()

###### public void Hide()

###### private void Refresh()

###### private void AssignPreview([ColossalFramework.Importers.Image](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Importers.Image) image)

###### private void LoadImageThreaded(string path, uint flags)

###### private void ShowError(string path)

###### public void LoadSelected()

###### public void OnHeightmapSelectionChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int index)

###### private void Update()

###### public void OnApply()

###### private System.Collections.IEnumerator LoadHeightMap8(byte[] heightmap, int scale)

###### private System.Collections.IEnumerator LoadHeightMap16(byte[] heightmap)

###### private void <Refresh>m__11D()

###### private void <Show>m__11E(float val)

###### private void <Hide>m__11F(float val)

###### private void <Hide>m__120()

###### private void <AssignPreview>m__121(float val)

###### private void <ShowError>m__124(float val)

###### private void <LoadSelected>m__125(float val)

###### private void <LoadSelected>m__126()

###### private void <LoadSelected>m__127(float val)

###### private void <LoadSelected>m__128()

