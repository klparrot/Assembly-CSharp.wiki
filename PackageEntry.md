# [PackageEntry](https://github.com/cities-skylines/Assembly-CSharp/wiki/PackageEntry)
**Base Class**: [ColossalFramework.UI.UICustomControl](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UICustomControl)  

## Fields
###### public [UnityEngine.Texture](http://docs.unity3d.com/ScriptReference/Texture.html) m_DefaultMapPreview

###### public [UnityEngine.Texture](http://docs.unity3d.com/ScriptReference/Texture.html) m_DefaultAssetPreview

###### public [UnityEngine.Texture](http://docs.unity3d.com/ScriptReference/Texture.html) m_DefaultColorCorrectionPreview

###### private [ColossalFramework.UI.UITextureSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureSprite) m_Image

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_NameLabel

###### private [ColossalFramework.UI.UICheckBox](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UICheckBox) m_ActiveCheckbox

###### private [ColossalFramework.Packaging.Package](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package) m_Package

###### private [ColossalFramework.Packaging.Package.Asset](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package.Asset) m_Asset

###### private [ColossalFramework.Steamworks.PublishedFileId](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Steamworks.PublishedFileId) m_PublishedFileId

###### private [ColossalFramework.Plugins.PluginManager.PluginInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Plugins.PluginManager.PluginInfo) m_PluginInfo

###### private [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_ShareButton

###### private [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_DeleteButton

###### private [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_ViewButton

###### private [ColossalFramework.UI.UIProgressBar](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIProgressBar) m_UpdateBar

###### private bool m_WasVisible

###### private bool m_FirstClipCheck

###### private string m_EntryName

###### private string m_AuthorName

###### private bool m_DetailsPending

###### private [ColossalFramework.Steamworks.UGCDetails](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Steamworks.UGCDetails) m_WorkshopDetails

## Properties
###### private bool isWorkshopItem { get; }

###### public string entryName { get; set; }

###### public string authorName { get; set; }

###### public bool entryActive { get; set; }

###### public [ColossalFramework.Packaging.Package](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package) package { get; set; }

###### public [ColossalFramework.Packaging.Package.Asset](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package.Asset) asset { get; set; }

###### public [ColossalFramework.Plugins.PluginManager.PluginInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Plugins.PluginManager.PluginInfo) pluginInfo { get; set; }

###### public [ColossalFramework.Steamworks.PublishedFileId](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Steamworks.PublishedFileId) publishedFileId { get; set; }

## Methods
###### private static string FormatPackageName(string entryName, string authorName, bool isWorkshopItem)

###### private void Awake()

###### public void OpenWorkshopInSteam([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) c, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### public void RequestDetails()

###### private void OnDestroy()

###### private void OnVisibilityChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) c, bool visible)

###### private void OnDetailsReceived([ColossalFramework.Steamworks.UGCDetails](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Steamworks.UGCDetails) details, bool ioError)

###### private void OnCheckedChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) c, bool check)

###### private void OnClipVisibilityChanged(bool visible)

###### private void Update()

###### private void OnDelete([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) component, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnShare([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) component, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void <OnDelete>m__C8([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int ret)

###### private void <OnDelete>m__C9([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int ret)

