# [WorkshopModUploadPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/WorkshopModUploadPanel)
**Base Class**: [ColossalFramework.UI.UICustomControl](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UICustomControl)  

## Fields
###### public [UnityEngine.Texture](http://docs.unity3d.com/ScriptReference/Texture.html) m_DefaultModPreviewTexture

###### private [ColossalFramework.UI.UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_Title

###### private [ColossalFramework.UI.UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_Desc

###### private [ColossalFramework.UI.UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_ChangeNote

###### private [ColossalFramework.UI.UITextureSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureSprite) m_SnapShot

###### private [ColossalFramework.UI.UIProgressBar](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIProgressBar) m_UpdateBar

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_UpdateText

###### private [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_ShareButton

###### private [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_LegalLink

###### private [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_FolderSelect

###### private [ColossalFramework.UI.UICheckBox](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UICheckBox) m_IncludeSource

###### private string m_TargetFolder

###### private [ColossalFramework.Steamworks.UGCHandle](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Steamworks.UGCHandle) m_CurrentHandle

###### private [ColossalFramework.Steamworks.PublishedFileId](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Steamworks.PublishedFileId) m_PublishedFileId

###### private string m_StagingPath

###### private string m_PreviewPath

###### private string m_ContentPath

###### private ColossalFramework.IO.FileSystemReporter[] m_FileSystemReporter

###### private static string[] m_Extensions

###### private const string kPreviewImage = PreviewImage.png

## Methods
###### private void Awake()

###### private void OnEnable()

###### private void OnDisable()

###### private void Update()

###### private void OnResolutionChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) previousResolution, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) currentResolution)

###### private void Refresh(object sender, [ColossalFramework.IO.ReporterEventArgs](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.ReporterEventArgs) e)

###### private void OnVisibilityChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### private void UpdateItem()

###### public void OnLegalAgreement([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) component, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### public void OnFolderSelect([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) component, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### public void OnShare([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) component, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### public void OnClosed()

###### private void OnItemSubmitted([ColossalFramework.Steamworks.SubmitItemUpdateResult](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Steamworks.SubmitItemUpdateResult) res, bool ioError)

###### private void OnItemCreated([ColossalFramework.Steamworks.CreateItemResult](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Steamworks.CreateItemResult) res, bool ioError)

###### private void StartWatchingPath()

###### private void StopWatchingPath()

###### private void PrepareStagingArea([UnityEngine.Texture](http://docs.unity3d.com/ScriptReference/Texture.html) previewTexture)

###### public void SetAsset(string folder, [ColossalFramework.Steamworks.PublishedFileId](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Steamworks.PublishedFileId) id)

###### public void SetAsset(string folder)

###### private void ReloadPreviewImage()

###### private void SetAssetInternal(string folder)

###### private void <Refresh>m__EB()

