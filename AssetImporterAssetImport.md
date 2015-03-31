# public class [AssetImporterAssetImport](https://github.com/cities-skylines/Assembly-CSharp/wiki/AssetImporterAssetImport)
**Base Class**: [AssetImporterPanelBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/AssetImporterPanelBase)  

## Fields
###### public [PreviewCamera](https://github.com/cities-skylines/Assembly-CSharp/wiki/PreviewCamera) m_PreviewCamera

###### public float m_RotationSpeed

###### public int thumbWidth

###### public int thumbHeight

###### private [UITextureSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureSprite) m_LargePreview

###### private [UITextureSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureSprite) m_SmallPreview

###### private [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_ContinueButton

###### private [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_BackButton

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_LoadingLabel

###### private [Transform](http://docs.unity3d.com/ScriptReference/Transform.html) m_LoadingProgress

###### private [UIListBox](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIListBox) m_FileList

###### private [GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) m_CurrentlyImportedAsset

###### private [GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) m_LODObject

###### private [GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) m_LastImportedAsset

###### private [GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) m_LastLODObject

###### private bool m_ImportWasDefault

###### private bool m_LastImportWasDefault

###### private [UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_Scale

###### private [UICheckBox](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UICheckBox) m_BottomPivot

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_Rotation

###### private [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_CachedMesh

###### private [Task[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task) m_CompressTasks

###### private [Task[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task) m_LodTasks

###### private List\<[Task[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task)\> m_PostprocessTasks

###### private List\<string\> m_PostprocessTaskNames

###### private bool m_NeedToBuildLODModel

###### private bool m_NeedToBakeLODTextures

###### private string m_LastImportFileName

###### private [FileSystemReporter[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.FileSystemReporter) m_FileSystemReporter

###### public static string m_AssetsPath

###### private static string[] m_ModelExtensions

###### private static string[] sTextureExtensions

###### private static string[] sDiffuseTextureSignature

###### private static string[] sACITextureSignature

###### private static string[] sXYSTextureSignature

###### private static string[] sXYCATextureSignature

###### private static string sLODModelSignature

## Properties
###### private [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) selectedTemplate { get; }

###### private bool hasPreview { get; }

###### private bool loadExistingDecoration { get; }

###### public static string assetImportPath { get; }

###### public int showGrid { get; set; }

## Constructors
###### static AssetImporterAssetImport()

## Methods
###### public void Reset()

###### private void Awake()

###### private void OnDestroy()

###### protected void Update()

###### private void OnContinue([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnBack([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### public void OnFileSelectionChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int index)

###### private void ImportDefault()

###### private void OnFileListVisibilityChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### public void OnOpenLargePreview()

###### public void OnCloseLargePreview()

###### public void OnScaleSubmitted()

###### public void OnBottomPivotChanged()

###### public void OnRotateX()

###### public void OnRotateY()

###### public void OnRotateZ()

###### public void OnViewModeSelectionChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int index)

###### public void OpenFolder()

###### private void RefreshAssetList(object sender, [ReporterEventArgs](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.ReporterEventArgs) e)

###### private void RefreshAssetList(string[] extensions)

###### private void DestroyLastLODAsset()

###### private void DestroyLastImportedAsset()

###### private void Import(string fileName)

###### private [Task](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task) BakeLODTextures([GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) sourceObject, [GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) targetObject)

###### private [Task](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task) CreateLOD([GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) sourceObject, [GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) targetObject)

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) GetScaleMesh()

###### private void GenerateAssetData([GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) instance)

###### private void GenerateAssetData([GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) instance, bool fromDefaultImport)

###### private static void BuildDummyLODTextures([GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) LODObject)

###### private void Blit([Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) src, [Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) dst, int srcw, int srch, int dstw, int tgtx, int tgty)

###### private void AddInfoToAtlas([UITextureAtlas](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureAtlas) atlas, string name, int xpos, int ypos)

###### private void ApplyFilter([Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) src, [Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) dst, Func\<[Color32](http://docs.unity3d.com/ScriptReference/Color32.html), [Color32](http://docs.unity3d.com/ScriptReference/Color32.html)\> filter)

###### private [Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) GenerateThumbnail()

###### private bool LoadThumbnail(string variant, ref [Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) result)

###### private void CreateThumbnails()

###### private void FinalizeImport()

###### private static T CopyComponent(T component, [GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) target)

###### protected void ClearDecorations([BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) instance)

###### private void CreateInfo()

###### private [Task](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task) LoadTextures(string fileName, [Task](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task)\<[GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html)\> modelLoad)

###### private [Task](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task) LoadTreeTextures(string fileName, [Task](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task)\<[GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html)\> modelLoad)

###### private static [Task](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task) LoadLODTextures(string fileName, [GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) lodObject)

###### private static string[] FilterTextureExtensions(string basePathName, string[] extensions, bool lod, string[] signatures)

###### private static bool CheckResolutions([Image[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Importers.Image) images)

###### private static bool CheckResolutions(out int width, out int height, [Image[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Importers.Image) images)

###### private static [Image[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Importers.Image) ExtractImages([Task`1[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task) tasks)

###### private static void ApplyTexture([GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) target, string sampler, [Texture](http://docs.unity3d.com/ScriptReference/Texture.html) texture)

###### private static [Task](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task) LoadLODDiffuseTexture(string textureBaseName, [GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) LODmodel, [TaskDistributor](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.TaskDistributor) subDistributor)

###### private static [Task](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task) LoadDiffuseTexture(string textureBaseName, [Task](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task)\<[GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html)\> modelLoad, [TaskDistributor](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.TaskDistributor) subDistributor)

###### private static void LoadLODXYSTexture(string textureBaseName, [GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) LODobject, [TaskDistributor](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.TaskDistributor) subDistributor)

###### private static void LoadXYCATexture(string textureBaseName, [Task](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task)\<[GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html)\> modelLoad, [TaskDistributor](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.TaskDistributor) subDistributor)

###### private static void LoadXYSTexture(string textureBaseName, [Task](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task)\<[GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html)\> modelLoad, [TaskDistributor](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.TaskDistributor) subDistributor)

###### private static void LoadLODACITexture(string textureBaseName, [GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) LODobject, [TaskDistributor](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.TaskDistributor) subDistributor)

###### private static void LoadACITexture(string textureBaseName, [Task](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task)\<[GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html)\> modelLoad, [TaskDistributor](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.TaskDistributor) subDistributor)

###### private [Task](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task) CompressTexture(string texName, bool linear)

###### private void OnKeyDown([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIKeyEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

