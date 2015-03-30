# [SaveAssetPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/SaveAssetPanel)
**Base Class**: LoadSavePanelBase<[CustomAssetMetaData](https://github.com/cities-skylines/Assembly-CSharp/wiki/CustomAssetMetaData)>  

## Fields
###### public [UnityEngine.Texture](http://docs.unity3d.com/ScriptReference/Texture.html) m_DefaultAssetPreviewTexture

###### public ColossalFramework.UI.UIComponent[] m_TabFocusList

###### private ColossalFramework.IO.FileSystemReporter[] m_FileSystemReporter

###### private System.Collections.Generic.List<string> m_SnapshotPaths

###### private [ColossalFramework.UI.UITextureSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureSprite) m_SnapShotSprite

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_CurrentSnapShot

###### private int m_CurrentSnapshot

###### private [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_SaveButton

###### private [ColossalFramework.UI.UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_AssetName

###### private [ColossalFramework.UI.UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_AssetDesc

###### private [ColossalFramework.UI.UIListBox](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIListBox) m_FileList

###### private [ColossalFramework.UI.UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_SaveName

###### private [ColossalFramework.Threading.Task](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task) m_PackageSaveTask

###### private static string m_LastSaveName

###### private static string m_LastAssetName

###### private static string[] m_Extensions

###### public const int kPreviewWidth = 400

###### public const int kPreviewHeight = 224

## Properties
###### public static string lastLoadedName { set; }

###### public static string lastLoadedAsset { set; }

## Methods
###### protected void Awake()

###### private void OnVisibilityChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### private void OnResolutionChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) previousResolution, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) currentResolution)

###### private void OnEnterFocus([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIFocusEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIFocusEventParameter) p)

###### public void OnKeyDown([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIKeyEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

###### private void Refresh(object sender, [ColossalFramework.IO.ReporterEventArgs](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.ReporterEventArgs) e)

###### private void FetchSnapshots()

###### private void RefreshSnapshot()

###### private void PreviousSnapshot([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) c, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void NextSnapshot([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) c, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### protected void Refresh()

###### public void OnSaveNameChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, string text)

###### public void OnSaveSelectionChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int index)

###### private void OnItemDoubleClick([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int sel)

###### private bool CheckValid()

###### public void Update()

###### public void OnSave()

###### private void SaveRoutine(string fileName, string mapName)

###### private System.Collections.IEnumerator ThreadSaveDecoration([PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) newInfo)

###### private System.Collections.IEnumerator SaveAsset(string saveName, string assetName)

###### public void OpenSnapshotFolders()

###### private void <Refresh>m__5B()

###### private void <OnSave>m__5C([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int ret)

