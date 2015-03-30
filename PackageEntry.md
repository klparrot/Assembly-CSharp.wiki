# [PackageEntry](https://github.com/cities-skylines/Assembly-CSharp/wiki/PackageEntry)
**Base Class**: [UICustomControl](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UICustomControl)  

## Fields
###### public Texture m_DefaultMapPreview

###### public Texture m_DefaultAssetPreview

###### public Texture m_DefaultColorCorrectionPreview

###### private [UITextureSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureSprite) m_Image

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_NameLabel

###### private [UICheckBox](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UICheckBox) m_ActiveCheckbox

###### private [Package](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package) m_Package

###### private [Asset](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package.Asset) m_Asset

###### private [PublishedFileId](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Steamworks.PublishedFileId) m_PublishedFileId

###### private [PluginInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Plugins.PluginManager.PluginInfo) m_PluginInfo

###### private [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_ShareButton

###### private [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_DeleteButton

###### private [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_ViewButton

###### private [UIProgressBar](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIProgressBar) m_UpdateBar

###### private bool m_WasVisible

###### private bool m_FirstClipCheck

###### private string m_EntryName

###### private string m_AuthorName

###### private bool m_DetailsPending

###### private [UGCDetails](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Steamworks.UGCDetails) m_WorkshopDetails

## Properties
###### private bool isWorkshopItem { get; }

###### public string entryName { get; set; }

###### public string authorName { get; set; }

###### public bool entryActive { get; set; }

###### public [Package](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package) package { get; set; }

###### public [Asset](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package.Asset) asset { get; set; }

###### public [PluginInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Plugins.PluginManager.PluginInfo) pluginInfo { get; set; }

###### public [PublishedFileId](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Steamworks.PublishedFileId) publishedFileId { get; set; }

## Methods
###### private static string FormatPackageName(string entryName, string authorName, bool isWorkshopItem)

###### private void Awake()

###### public void OpenWorkshopInSteam([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) c, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### public void RequestDetails()

###### private void OnDestroy()

###### private void OnVisibilityChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) c, bool visible)

###### private void OnDetailsReceived([UGCDetails](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Steamworks.UGCDetails) details, bool ioError)

###### private void OnCheckedChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) c, bool check)

###### private void OnClipVisibilityChanged(bool visible)

###### private void Update()

###### private void OnDelete([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) component, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnShare([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) component, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void <OnDelete>m__C8([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int ret)

###### private void <OnDelete>m__C9([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int ret)

