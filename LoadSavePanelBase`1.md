# public abstract class [LoadSavePanelBase\<T\>](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadSavePanelBase`1)
**Base Class**: [ToolsModifierControl](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolsModifierControl)  

## Fields
###### private List\<T\> m_MetaDataList

###### private List\<string\> m_StringsList

###### private List\<[Asset](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package.Asset)\> m_AssetsList

## Methods
###### public void OnClosed()

###### private void OnEnable()

###### private void OnDisable()

###### protected void Refresh()

###### protected void OnDelete(string saveName)

###### private bool DoDelete(string path)

###### protected void ClearListing()

###### protected void AddToListing(string text, [Asset](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package.Asset) asset, T mmd)

###### protected string[] GetListingItems()

###### protected string GetListingItem(int index)

###### protected int FindIndexOf(string text)

###### protected string GetListingName(int index)

###### protected [Asset](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package.Asset) GetListingData(int index)

###### protected T GetListingMetaData(int index)

###### protected string GetListingPath(int index)

###### protected string GetListingPackageName(int index)

###### protected int GetListingCount()

