# [CitizenInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInfo)
**Base Class**: [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo)  

## Fields
###### public [Citizen.Gender](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Gender) m_gender

###### public [Citizen.AgePhase](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.AgePhase) m_agePhase

###### public [ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) m_class

###### public [ItemClass.Placement](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Placement) m_placementStyle

###### public [ItemClass.Availability](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Availability) m_availableIn

###### public [UnityEngine.SkinnedMeshRenderer](http://docs.unity3d.com/ScriptReference/SkinnedMeshRenderer.html) m_skinRenderer

###### public [UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) m_lodObject

###### public float m_walkSpeed

###### public float m_radius

###### public float m_height

###### public [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMesh

###### public [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_lodMaterial

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) m_color0

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) m_color1

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) m_color2

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) m_color3

###### public float m_maxRenderDistance

###### public float m_lodRenderDistance

###### public [CitizenAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenAI) m_citizenAI

###### private bool m_undergroundMode

###### private [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_material

###### private [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_undergroundMaterial

###### private [UnityEngine.Renderer](http://docs.unity3d.com/ScriptReference/Renderer.html) m_renderer

###### private [UnityEngine.Animator](http://docs.unity3d.com/ScriptReference/Animator.html) m_animator

###### public [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMeshCombined1

###### public [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMeshCombined4

###### public [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMeshCombined8

###### public [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMeshCombined16

###### public [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_lodMaterialCombined

###### public [UnityEngine.Matrix4x4[]](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) m_lodLocations

###### public [UnityEngine.Color[]](http://docs.unity3d.com/ScriptReference/Color.html) m_lodColors

###### public int m_lodCount

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_lodMin

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_lodMax

###### public [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_undergroundLodMaterial

###### public [UnityEngine.Matrix4x4[]](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) m_undergroundLodLocations

###### public [UnityEngine.Color[]](http://docs.unity3d.com/ScriptReference/Color.html) m_undergroundLodColors

###### public int m_undergroundLodCount

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_undergroundLodMin

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_undergroundLodMax

###### public const int VariationCount = 8

## Methods
###### public void InitializePrefab()

###### public void DestroyPrefab()

###### public void RefreshLevelOfDetail()

###### public void InitializePrefabInstance()

###### public void DestroyPrefabInstance()

###### public void SetRenderParameters([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [UnityEngine.Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) rotation, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color, int state, bool underground)

###### private void GenerateCombinedLodMesh()

###### public [PrefabAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabAI) GetAI()

###### public [ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) GetService()

###### public [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) GetSubService()

