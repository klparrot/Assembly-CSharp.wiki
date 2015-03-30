# public class [WorkshopAssetUploadPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/WorkshopAssetUploadPanel)
**Base Class**: [UICustomControl](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UICustomControl)  

## Fields
###### public [Texture](http://docs.unity3d.com/ScriptReference/Texture.html) m_DefaultMapPreviewTexture

###### public [Texture](http://docs.unity3d.com/ScriptReference/Texture.html) m_DefaultAssetPreviewTexture

###### public [Texture](http://docs.unity3d.com/ScriptReference/Texture.html) m_DefaultColorCorrectionPreviewTexture

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_Caption

###### private [UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_Title

###### private [UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_Desc

###### private [UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_ChangeNote

###### private [UITextureSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureSprite) m_SnapShot

###### private [UIProgressBar](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIProgressBar) m_UpdateBar

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_UpdateText

###### private [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_ShareButton

###### private [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_LegalLink

###### private [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_FolderSelect

###### private [Asset](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package.Asset) m_TargetAsset

###### private [UGCHandle](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Steamworks.UGCHandle) m_CurrentHandle

###### private [PublishedFileId](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Steamworks.PublishedFileId) m_PublishedFileId

###### private string m_StagingPath

###### private string m_PreviewPath

###### private string m_ContentPath

###### private string[] m_Tags

###### private [FileSystemReporter[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.FileSystemReporter) m_FileSystemReporter

###### private static string[] m_Extensions

###### private const string kPreviewImage = PreviewImage.png

## Constructors
###### static WorkshopAssetUploadPanel()

## Methods
###### private void Awake()

###### private void OnEnable()

###### private void OnDisable()

###### private void Update()

###### private void OnResolutionChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) previousResolution, [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) currentResolution)

###### private void Refresh(object sender, [ReporterEventArgs](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.ReporterEventArgs) e)

###### private void OnVisibilityChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### private void UpdateItem()

###### public void OnLegalAgreement([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) component, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### public void OnFolderSelect([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) component, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### public void OnShare([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) component, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### public void OnClosed()

###### private void OnItemSubmitted([SubmitItemUpdateResult](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Steamworks.SubmitItemUpdateResult) res, bool ioError)

###### private void OnItemCreated([CreateItemResult](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Steamworks.CreateItemResult) res, bool ioError)

###### private void StartWatchingPath()

###### private void StopWatchingPath()

###### private void PrepareStagingArea([Texture](http://docs.unity3d.com/ScriptReference/Texture.html) previewTexture)

###### public void SetAsset([Asset](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package.Asset) asset, [PublishedFileId](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Steamworks.PublishedFileId) id)

###### public void SetAsset([Asset](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package.Asset) asset)

###### private void ReloadPreviewImage()

###### private void SetAssetInternal([Asset](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package.Asset) asset)

