# public class [SaveAssetPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/SaveAssetPanel)
**Base Class**: [LoadSavePanelBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadSavePanelBase`1)\<[CustomAssetMetaData](https://github.com/cities-skylines/Assembly-CSharp/wiki/CustomAssetMetaData)\>  

## Fields
###### public [Texture](http://docs.unity3d.com/ScriptReference/Texture.html) m_DefaultAssetPreviewTexture

###### public [UIComponent[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_TabFocusList

###### private [FileSystemReporter[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.FileSystemReporter) m_FileSystemReporter

###### private List\<string\> m_SnapshotPaths

###### private [UITextureSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureSprite) m_SnapShotSprite

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_CurrentSnapShot

###### private int m_CurrentSnapshot

###### private [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_SaveButton

###### private [UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_AssetName

###### private [UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_AssetDesc

###### private [UIListBox](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIListBox) m_FileList

###### private [UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_SaveName

###### private [Task](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task) m_PackageSaveTask

###### private static string m_LastSaveName

###### private static string m_LastAssetName

###### private static string[] m_Extensions

###### public const int kPreviewWidth = 400

###### public const int kPreviewHeight = 224

## Properties
###### public static string lastLoadedName { set; }

###### public static string lastLoadedAsset { set; }

## Constructors
###### static SaveAssetPanel()

## Methods
###### protected void Awake()

###### private void OnVisibilityChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### private void OnResolutionChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) previousResolution, [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) currentResolution)

###### private void OnEnterFocus([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIFocusEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIFocusEventParameter) p)

###### public void OnKeyDown([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIKeyEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

###### private void Refresh(object sender, [ReporterEventArgs](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.ReporterEventArgs) e)

###### private void FetchSnapshots()

###### private void RefreshSnapshot()

###### private void PreviousSnapshot([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) c, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void NextSnapshot([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) c, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### protected void Refresh()

###### public void OnSaveNameChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, string text)

###### public void OnSaveSelectionChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int index)

###### private void OnItemDoubleClick([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int sel)

###### private bool CheckValid()

###### public void Update()

###### public void OnSave()

###### private void SaveRoutine(string fileName, string mapName)

###### private IEnumerator ThreadSaveDecoration([PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) newInfo)

###### private IEnumerator SaveAsset(string saveName, string assetName)

###### public void OpenSnapshotFolders()

