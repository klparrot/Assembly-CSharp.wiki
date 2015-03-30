# [ColorCorrectionManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ColorCorrectionManager)
**Base Class**: ColossalFramework.SingletonResource<[ColorCorrectionManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ColorCorrectionManager)>  

## Fields
###### public ColossalFramework.Texture3DWrapper[] m_BuiltinLUTs

###### private ColossalFramework.IO.FileSystemReporter[] m_FileSystemReporter

###### private System.Collections.Generic.List<[ColossalFramework.Packaging.Package](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package)> m_TransientPackages

###### private System.Collections.Generic.List<[ColossalFramework.Packaging.Package.Asset](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package.Asset)> m_UserAssets

###### private [ColossalFramework.Texture3DWrapper](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Texture3DWrapper) m_LUTWrapper

###### private [ColossalFramework.SavedInt](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInt) m_SavedBuiltin

###### private [ColossalFramework.SavedString](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedString) m_SavedAsset

###### private static string[] m_Extensions

###### private static string m_ColorCorrectionsPath

## Properties
###### public static string colorCorrectionsPath { get; }

###### public int lastSelection { get; }

###### public int currentSelection { set; }

###### public string[] items { get; }

## Methods
###### private void Awake()

###### private void Start()

###### private void OnDestroy()

###### private void Refresh(object sender, [ColossalFramework.IO.ReporterEventArgs](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.ReporterEventArgs) e)

###### public void SetLUT([UnityEngine.Texture3D](http://docs.unity3d.com/ScriptReference/Texture3D.html) desired)

###### private void UpdateItems()

###### private void <Refresh>m__13E()

