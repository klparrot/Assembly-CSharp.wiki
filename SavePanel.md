# [SavePanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/SavePanel)
**Base Class**: LoadSavePanelBase<[SaveGameMetaData](https://github.com/cities-skylines/Assembly-CSharp/wiki/SaveGameMetaData)>  

## Fields
###### public ColossalFramework.UI.UIComponent[] m_TabFocusList

###### private [ColossalFramework.UI.UIListBox](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIListBox) m_FileList

###### private [ColossalFramework.UI.UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_SaveName

###### private [ColossalFramework.UI.UITextureSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureSprite) m_SnapShotSprite

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_CityName

###### private [ColossalFramework.UI.UICheckBox](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UICheckBox) m_UseCloud

###### private [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_SaveButton

###### private [ColossalFramework.Threading.Task](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task) m_PackageSaveTask

###### private [ColossalFramework.Threading.Task](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task) m_SnapshotImageTask

###### private object m_ImagesLock

###### private [ColossalFramework.Importers.Image](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Importers.Image) m_SnapshotImage

###### private [ColossalFramework.Importers.Image](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Importers.Image) m_SnapshotSteamImage

###### private static string m_LastSaveName

###### private static bool m_IsSaving

###### public const int kPreviewWidth = 400

###### public const int kPreviewHeight = 224

## Properties
###### public static string lastLoadedName { set; }

###### public static bool isSaving { get; }

## Methods
###### protected void Awake()

###### private void OnVisibilityChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### private System.Collections.IEnumerator Snapshot(int width, int height)

###### private void OnResolutionChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) previousResolution, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) currentResolution)

###### private void OnEnterFocus([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIFocusEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIFocusEventParameter) p)

###### public void OnKeyDown([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIKeyEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

###### protected void Refresh()

###### public void OnSaveNameChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, string text)

###### public void OnSaveSelectionChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int index)

###### private void OnItemDoubleClick([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int sel)

###### public void QuickSave(string savename)

###### public bool SaveGame(string savename)

###### private bool CheckValid()

###### public void Update()

###### public void OnSave()

###### private void SaveRoutine(string fileName, string savePath, bool useCloud)

###### private System.Collections.IEnumerator SaveGame(string saveName, string savePath, bool useCloud)

###### private static string GetSavePathName(string saveName)

