# class [InfoRenderer](https://github.com/cities-skylines/Assembly-CSharp/wiki/PreviewCamera.InfoRenderer)

## Fields
###### public [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_PreviewCubeMaterial

###### private [Camera](http://docs.unity3d.com/ScriptReference/Camera.html) m_TargetCamera

###### private [MaterialPropertyBlock](http://docs.unity3d.com/ScriptReference/MaterialPropertyBlock.html) m_MaterialBlock

###### private [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_PreviewCube

###### private [MeshFilter](http://docs.unity3d.com/ScriptReference/MeshFilter.html) m_Filter

###### private [Bounds](http://docs.unity3d.com/ScriptReference/Bounds.html) m_Bounds

###### private [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) m_CachedBuildingInfo

## Properties
###### private [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) buildingInfo { get; }

###### public [Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) matrix { get; set; }

###### public [MeshFilter](http://docs.unity3d.com/ScriptReference/MeshFilter.html) target { get; set; }

###### public bool hasMesh { get; }

###### public [Bounds](http://docs.unity3d.com/ScriptReference/Bounds.html) bounds { get; }

###### public float burnedAmount { get; set; }

###### public bool showGrid { get; set; }

## Methods
###### private void RecalculateBounds()

###### public void Initialize([Camera](http://docs.unity3d.com/ScriptReference/Camera.html) camera)

###### public static void FullShading()

###### public static void LightingOnly()

###### private static [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) CreatePreviewCube()

###### private void DrawCube([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) scale, [Color](http://docs.unity3d.com/ScriptReference/Color.html) color)

###### public void Render()

