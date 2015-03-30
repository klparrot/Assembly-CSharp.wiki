# [InfoRenderer](https://github.com/cities-skylines/Assembly-CSharp/wiki/PreviewCamera.InfoRenderer)

## Fields
###### public Material m_PreviewCubeMaterial

###### private Camera m_TargetCamera

###### private MaterialPropertyBlock m_MaterialBlock

###### private Mesh m_PreviewCube

###### private MeshFilter m_Filter

###### private Bounds m_Bounds

###### private [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) m_CachedBuildingInfo

###### private Matrix4x4 <matrix>k__BackingField

###### private float <burnedAmount>k__BackingField

###### private bool <showGrid>k__BackingField

## Properties
###### private [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) buildingInfo { get; }

###### public Matrix4x4 matrix { get; set; }

###### public MeshFilter target { get; set; }

###### public bool hasMesh { get; }

###### public Bounds bounds { get; }

###### public float burnedAmount { get; set; }

###### public bool showGrid { get; set; }

## Methods
###### private void RecalculateBounds()

###### public void Initialize(Camera camera)

###### public static void FullShading()

###### public static void LightingOnly()

###### private static Mesh CreatePreviewCube()

###### private void DrawCube(Vector3 position, Vector3 scale, Color color)

###### public void Render()

