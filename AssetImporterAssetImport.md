# [AssetImporterAssetImport](https://github.com/cities-skylines/Assembly-CSharp/wiki/AssetImporterAssetImport)
**Base Class**: [AssetImporterPanelBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/AssetImporterPanelBase)  

## Fields
###### public [PreviewCamera](https://github.com/cities-skylines/Assembly-CSharp/wiki/PreviewCamera) m_PreviewCamera

###### public float m_RotationSpeed

###### public int thumbWidth

###### public int thumbHeight

###### private [ColossalFramework.UI.UITextureSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureSprite) m_LargePreview

###### private [ColossalFramework.UI.UITextureSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureSprite) m_SmallPreview

###### private [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_ContinueButton

###### private [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_BackButton

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_LoadingLabel

###### private [UnityEngine.Transform](http://docs.unity3d.com/ScriptReference/Transform.html) m_LoadingProgress

###### private [ColossalFramework.UI.UIListBox](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIListBox) m_FileList

###### private [UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) m_CurrentlyImportedAsset

###### private [UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) m_LODObject

###### private [UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) m_LastImportedAsset

###### private [UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) m_LastLODObject

###### private bool m_ImportWasDefault

###### private bool m_LastImportWasDefault

###### private [ColossalFramework.UI.UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_Scale

###### private [ColossalFramework.UI.UICheckBox](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UICheckBox) m_BottomPivot

###### private [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_Rotation

###### private [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_CachedMesh

###### private ColossalFramework.Threading.Task[] m_CompressTasks

###### private ColossalFramework.Threading.Task[] m_LodTasks

###### private System.Collections.Generic.List<ColossalFramework.Threading.Task[]> m_PostprocessTasks

###### private System.Collections.Generic.List<string> m_PostprocessTaskNames

###### private bool m_NeedToBuildLODModel

###### private bool m_NeedToBakeLODTextures

###### private string m_LastImportFileName

###### private ColossalFramework.IO.FileSystemReporter[] m_FileSystemReporter

###### public static string m_AssetsPath

###### private static string[] m_ModelExtensions

###### private static string[] sTextureExtensions

###### private static string[] sDiffuseTextureSignature

###### private static string[] sACITextureSignature

###### private static string[] sXYSTextureSignature

###### private static string[] sXYCATextureSignature

###### private static string sLODModelSignature

###### private static System.Func<[UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html), [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html)> <>f__am$cache25

###### private static System.Func<[UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html), [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html)> <>f__am$cache26

###### private static System.Func<[UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html), [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html)> <>f__am$cache27

###### private static System.Func<[UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html), [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html)> <>f__am$cache28

## Properties
###### private [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) selectedTemplate { get; }

###### private bool hasPreview { get; }

###### private bool loadExistingDecoration { get; }

###### public static string assetImportPath { get; }

###### public int showGrid { get; set; }

## Methods
###### public void Reset()

###### private void Awake()

###### private void OnDestroy()

###### protected void Update()

###### private void OnContinue([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnBack([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### public void OnFileSelectionChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int index)

###### private void ImportDefault()

###### private void OnFileListVisibilityChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### public void OnOpenLargePreview()

###### public void OnCloseLargePreview()

###### public void OnScaleSubmitted()

###### public void OnBottomPivotChanged()

###### public void OnRotateX()

###### public void OnRotateY()

###### public void OnRotateZ()

###### public void OnViewModeSelectionChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int index)

###### public void OpenFolder()

###### private void RefreshAssetList(object sender, [ColossalFramework.IO.ReporterEventArgs](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.ReporterEventArgs) e)

###### private void RefreshAssetList(string[] extensions)

###### private void DestroyLastLODAsset()

###### private void DestroyLastImportedAsset()

###### private void Import(string fileName)

###### private [ColossalFramework.Threading.Task](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task) BakeLODTextures([UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) sourceObject, [UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) targetObject)

###### private [ColossalFramework.Threading.Task](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task) CreateLOD([UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) sourceObject, [UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) targetObject)

###### private [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) GetScaleMesh()

###### private void GenerateAssetData([UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) instance)

###### private void GenerateAssetData([UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) instance, bool fromDefaultImport)

###### private static void BuildDummyLODTextures([UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) LODObject)

###### private void Blit([UnityEngine.Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) src, [UnityEngine.Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) dst, int srcw, int srch, int dstw, int tgtx, int tgty)

###### private void AddInfoToAtlas([ColossalFramework.UI.UITextureAtlas](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureAtlas) atlas, string name, int xpos, int ypos)

###### private void ApplyFilter([UnityEngine.Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) src, [UnityEngine.Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) dst, System.Func<[UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html), [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html)> filter)

###### private [UnityEngine.Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) GenerateThumbnail()

###### private bool LoadThumbnail(string variant, ref [UnityEngine.Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) result)

###### private void CreateThumbnails()

###### private void FinalizeImport()

###### private static T CopyComponent(T component, [UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) target)

###### protected void ClearDecorations([BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) instance)

###### private void CreateInfo()

###### private [ColossalFramework.Threading.Task](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task) LoadTextures(string fileName, ColossalFramework.Threading.Task<[UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html)> modelLoad)

###### private [ColossalFramework.Threading.Task](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task) LoadTreeTextures(string fileName, ColossalFramework.Threading.Task<[UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html)> modelLoad)

###### private static [ColossalFramework.Threading.Task](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task) LoadLODTextures(string fileName, [UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) lodObject)

###### private static string[] FilterTextureExtensions(string basePathName, string[] extensions, bool lod, string[] signatures)

###### private static bool CheckResolutions(ColossalFramework.Importers.Image[] images)

###### private static bool CheckResolutions(out int width, out int height, ColossalFramework.Importers.Image[] images)

###### private static ColossalFramework.Importers.Image[] ExtractImages(ColossalFramework.Threading.Task`1[ColossalFramework.Importers.Image][] tasks)

###### private static void ApplyTexture([UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) target, string sampler, [UnityEngine.Texture](http://docs.unity3d.com/ScriptReference/Texture.html) texture)

###### private static [ColossalFramework.Threading.Task](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task) LoadLODDiffuseTexture(string textureBaseName, [UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) LODmodel, [ColossalFramework.Threading.TaskDistributor](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.TaskDistributor) subDistributor)

###### private static [ColossalFramework.Threading.Task](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task) LoadDiffuseTexture(string textureBaseName, ColossalFramework.Threading.Task<[UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html)> modelLoad, [ColossalFramework.Threading.TaskDistributor](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.TaskDistributor) subDistributor)

###### private static void LoadLODXYSTexture(string textureBaseName, [UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) LODobject, [ColossalFramework.Threading.TaskDistributor](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.TaskDistributor) subDistributor)

###### private static void LoadXYCATexture(string textureBaseName, ColossalFramework.Threading.Task<[UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html)> modelLoad, [ColossalFramework.Threading.TaskDistributor](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.TaskDistributor) subDistributor)

###### private static void LoadXYSTexture(string textureBaseName, ColossalFramework.Threading.Task<[UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html)> modelLoad, [ColossalFramework.Threading.TaskDistributor](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.TaskDistributor) subDistributor)

###### private static void LoadLODACITexture(string textureBaseName, [UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) LODobject, [ColossalFramework.Threading.TaskDistributor](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.TaskDistributor) subDistributor)

###### private static void LoadACITexture(string textureBaseName, ColossalFramework.Threading.Task<[UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html)> modelLoad, [ColossalFramework.Threading.TaskDistributor](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.TaskDistributor) subDistributor)

###### private [ColossalFramework.Threading.Task](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task) CompressTexture(string texName, bool linear)

###### private void OnKeyDown([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIKeyEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

###### private void <RefreshAssetList>m__27()

###### private static [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) <CreateThumbnails>m__2A([UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) c)

###### private static [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) <CreateThumbnails>m__2B([UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) c)

###### private static [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) <CreateThumbnails>m__2C([UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) c)

###### private static [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) <CreateThumbnails>m__2D([UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) c)

