# public class [ColorCorrectionManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ColorCorrectionManager)
**Base Class**: [SingletonResource](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SingletonResource`1)\<[ColorCorrectionManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ColorCorrectionManager)\>  

## Fields
###### public [Texture3DWrapper[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Texture3DWrapper) m_BuiltinLUTs

###### private [FileSystemReporter[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.FileSystemReporter) m_FileSystemReporter

###### private List\<[Package](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package)\> m_TransientPackages

###### private List\<[Asset](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package.Asset)\> m_UserAssets

###### private [Texture3DWrapper](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Texture3DWrapper) m_LUTWrapper

###### private [SavedInt](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInt) m_SavedBuiltin

###### private [SavedString](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedString) m_SavedAsset

###### private static string[] m_Extensions

###### private static string m_ColorCorrectionsPath

## Properties
###### public static string colorCorrectionsPath { get; }

###### public int lastSelection { get; }

###### public int currentSelection { set; }

###### public string[] items { get; }

## Constructors
###### static ColorCorrectionManager()

## Methods
###### private void Awake()

###### private void Start()

###### private void OnDestroy()

###### private void Refresh(object sender, [ReporterEventArgs](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.ReporterEventArgs) e)

###### public void SetLUT([Texture3D](http://docs.unity3d.com/ScriptReference/Texture3D.html) desired)

###### private void UpdateItems()

