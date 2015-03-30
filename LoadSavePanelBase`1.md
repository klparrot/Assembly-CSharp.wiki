# [LoadSavePanelBase<T>](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadSavePanelBase`1)
**Base Class**: [ToolsModifierControl](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolsModifierControl)  

## Fields
###### private System.Collections.Generic.List<T> m_MetaDataList

###### private System.Collections.Generic.List<string> m_StringsList

###### private System.Collections.Generic.List<[ColossalFramework.Packaging.Package.Asset](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package.Asset)> m_AssetsList

## Methods
###### public void OnClosed()

###### private void OnEnable()

###### private void OnDisable()

###### protected void Refresh()

###### protected void OnDelete(string saveName)

###### private bool DoDelete(string path)

###### protected void ClearListing()

###### protected void AddToListing(string text, [ColossalFramework.Packaging.Package.Asset](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package.Asset) asset, T mmd)

###### protected string[] GetListingItems()

###### protected string GetListingItem(int index)

###### protected int FindIndexOf(string text)

###### protected string GetListingName(int index)

###### protected [ColossalFramework.Packaging.Package.Asset](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package.Asset) GetListingData(int index)

###### protected T GetListingMetaData(int index)

###### protected string GetListingPath(int index)

###### protected string GetListingPackageName(int index)

###### protected int GetListingCount()

