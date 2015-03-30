# [PreviewCamera.InfoRenderer](https://github.com/cities-skylines/Assembly-CSharp/wiki/PreviewCamera.InfoRenderer)

## Fields
###### public [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_PreviewCubeMaterial

###### private [UnityEngine.Camera](http://docs.unity3d.com/ScriptReference/Camera.html) m_TargetCamera

###### private [UnityEngine.MaterialPropertyBlock](http://docs.unity3d.com/ScriptReference/MaterialPropertyBlock.html) m_MaterialBlock

###### private [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_PreviewCube

###### private [UnityEngine.MeshFilter](http://docs.unity3d.com/ScriptReference/MeshFilter.html) m_Filter

###### private [UnityEngine.Bounds](http://docs.unity3d.com/ScriptReference/Bounds.html) m_Bounds

###### private [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) m_CachedBuildingInfo

###### private [UnityEngine.Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) <matrix>k__BackingField

###### private float <burnedAmount>k__BackingField

###### private bool <showGrid>k__BackingField

## Properties
###### private [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) buildingInfo { get; }

###### public [UnityEngine.Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) matrix { get; set; }

###### public [UnityEngine.MeshFilter](http://docs.unity3d.com/ScriptReference/MeshFilter.html) target { get; set; }

###### public bool hasMesh { get; }

###### public [UnityEngine.Bounds](http://docs.unity3d.com/ScriptReference/Bounds.html) bounds { get; }

###### public float burnedAmount { get; set; }

###### public bool showGrid { get; set; }

## Methods
###### private void RecalculateBounds()

###### public void Initialize([UnityEngine.Camera](http://docs.unity3d.com/ScriptReference/Camera.html) camera)

###### public static void FullShading()

###### public static void LightingOnly()

###### private static [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) CreatePreviewCube()

###### private void DrawCube([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) scale, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color)

###### public void Render()

