# public class [VehicleInfoBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfoBase)
**Base Class**: [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo)  

## Fields
###### public [VehicleInfoGen](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfoGen) m_generatedInfo

###### public GameObject m_lodObject

###### public Mesh m_mesh

###### public Mesh m_lodMesh

###### public Material m_material

###### public Material m_lodMaterial

###### public float m_lodRenderDistance

###### public float m_maxRenderDistance

###### public [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) m_lodMeshData

###### public Mesh m_lodMeshCombined1

###### public Mesh m_lodMeshCombined4

###### public Mesh m_lodMeshCombined8

###### public Mesh m_lodMeshCombined16

###### public Material m_lodMaterialCombined

###### public Matrix4x4[] m_lodTransforms

###### public Vector4[] m_lodLightStates

###### public Color[] m_lodColors

###### public int m_lodCount

###### public Vector3 m_lodMin

###### public Vector3 m_lodMax

###### public bool m_hasLodData

## Methods
###### protected void InitMeshInfo(Vector3 size)

###### protected void DestroyMeshInfo()

###### public void RefreshLevelOfDetail(Vector3 size)

###### public void InitMeshData(Rect atlasRect, Texture2D rgbAtlas, Texture2D xysAtlas, Texture2D aciAtlas)

