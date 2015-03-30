# public class [CitizenInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInfo)
**Base Class**: [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo)  

## Fields
###### public [Gender](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Gender) m_gender

###### public [AgePhase](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.AgePhase) m_agePhase

###### public [ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) m_class

###### public [Placement](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Placement) m_placementStyle

###### public [Availability](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Availability) m_availableIn

###### public SkinnedMeshRenderer m_skinRenderer

###### public GameObject m_lodObject

###### public float m_walkSpeed

###### public float m_radius

###### public float m_height

###### public Mesh m_lodMesh

###### public Material m_lodMaterial

###### public Color m_color0

###### public Color m_color1

###### public Color m_color2

###### public Color m_color3

###### public float m_maxRenderDistance

###### public float m_lodRenderDistance

###### public [CitizenAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenAI) m_citizenAI

###### private bool m_undergroundMode

###### private Material m_material

###### private Material m_undergroundMaterial

###### private Renderer m_renderer

###### private Animator m_animator

###### public Mesh m_lodMeshCombined1

###### public Mesh m_lodMeshCombined4

###### public Mesh m_lodMeshCombined8

###### public Mesh m_lodMeshCombined16

###### public Material m_lodMaterialCombined

###### public Matrix4x4[] m_lodLocations

###### public Color[] m_lodColors

###### public int m_lodCount

###### public Vector3 m_lodMin

###### public Vector3 m_lodMax

###### public Material m_undergroundLodMaterial

###### public Matrix4x4[] m_undergroundLodLocations

###### public Color[] m_undergroundLodColors

###### public int m_undergroundLodCount

###### public Vector3 m_undergroundLodMin

###### public Vector3 m_undergroundLodMax

###### public const int VariationCount = 8

## Methods
###### public void InitializePrefab()

###### public void DestroyPrefab()

###### public void RefreshLevelOfDetail()

###### public void InitializePrefabInstance()

###### public void DestroyPrefabInstance()

###### public void SetRenderParameters(Vector3 position, Quaternion rotation, Vector3 velocity, Color color, int state, bool underground)

###### private void GenerateCombinedLodMesh()

###### public [PrefabAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabAI) GetAI()

###### public [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) GetService()

###### public [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) GetSubService()

