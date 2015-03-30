# public class [BuildingInfoBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfoBase)
**Base Class**: [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo)  

## Fields
###### public [BuildingInfoGen](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfoGen) m_generatedInfo

###### public Mesh m_overrideMainMesh

###### public Renderer m_overrideMainRenderer

###### public GameObject m_lodObject

###### public Mesh m_mesh

###### public Mesh m_lodMesh

###### public Material m_material

###### public Material m_lodMaterial

###### public float m_minLodDistance

###### public float m_maxLodDistance

###### public [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) m_lodMeshData

###### public [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) m_lodMeshBase

###### public Mesh m_lodMeshCombined1

###### public Mesh m_lodMeshCombined4

###### public Mesh m_lodMeshCombined8

###### public Material m_lodMaterialCombined

###### public Matrix4x4[] m_lodLocations

###### public Vector4[] m_lodStates

###### public Vector4[] m_lodObjectIndices

###### public Color[] m_lodColors

###### public int m_lodCount

###### public Vector3 m_lodMin

###### public Vector3 m_lodMax

###### public Texture m_lodHeightMap

###### public Vector4 m_lodHeightMapping

###### public Vector4 m_lodSurfaceMapping

###### public bool m_hasLodData

###### public bool m_noBase

###### public bool m_requireHeightMap

## Methods
###### protected void InitMeshInfo(Vector3 size)

###### protected void DestroyMeshInfo()

###### public void RefreshLevelOfDetail(Vector3 size)

###### public void InitMeshData(Rect atlasRect, Texture2D rgbAtlas, Texture2D xysAtlas, Texture2D aciAtlas)

