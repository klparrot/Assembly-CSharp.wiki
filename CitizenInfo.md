# public class [CitizenInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInfo)
**Base Class**: [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo)  

## Fields
###### public [Gender](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Gender) m_gender

###### public [AgePhase](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.AgePhase) m_agePhase

###### public [ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) m_class

###### public [Placement](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Placement) m_placementStyle

###### public [Availability](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Availability) m_availableIn

###### public [SkinnedMeshRenderer](http://docs.unity3d.com/ScriptReference/SkinnedMeshRenderer.html) m_skinRenderer

###### public [GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) m_lodObject

###### public float m_walkSpeed

###### public float m_radius

###### public float m_height

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMesh

###### public [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_lodMaterial

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) m_color0

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) m_color1

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) m_color2

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) m_color3

###### public float m_maxRenderDistance

###### public float m_lodRenderDistance

###### public [CitizenAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenAI) m_citizenAI

###### private bool m_undergroundMode

###### private [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_material

###### private [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_undergroundMaterial

###### private [Renderer](http://docs.unity3d.com/ScriptReference/Renderer.html) m_renderer

###### private [Animator](http://docs.unity3d.com/ScriptReference/Animator.html) m_animator

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMeshCombined1

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMeshCombined4

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMeshCombined8

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMeshCombined16

###### public [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_lodMaterialCombined

###### public [Matrix4x4[]](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) m_lodLocations

###### public [Color[]](http://docs.unity3d.com/ScriptReference/Color.html) m_lodColors

###### public int m_lodCount

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_lodMin

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_lodMax

###### public [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_undergroundLodMaterial

###### public [Matrix4x4[]](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) m_undergroundLodLocations

###### public [Color[]](http://docs.unity3d.com/ScriptReference/Color.html) m_undergroundLodColors

###### public int m_undergroundLodCount

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_undergroundLodMin

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_undergroundLodMax

###### public const int VariationCount = 8

## Methods
###### public void InitializePrefab()

###### public void DestroyPrefab()

###### public void RefreshLevelOfDetail()

###### public void InitializePrefabInstance()

###### public void DestroyPrefabInstance()

###### public void SetRenderParameters([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) rotation, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, [Color](http://docs.unity3d.com/ScriptReference/Color.html) color, int state, bool underground)

###### private void GenerateCombinedLodMesh()

###### public [PrefabAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabAI) GetAI()

###### public [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) GetService()

###### public [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) GetSubService()

