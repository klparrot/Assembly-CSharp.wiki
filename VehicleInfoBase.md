# [VehicleInfoBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfoBase)
**Base Class**: [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo)  

## Fields
###### public [VehicleInfoGen](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfoGen) m_generatedInfo

###### public [UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) m_lodObject

###### public [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_mesh

###### public [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMesh

###### public [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_material

###### public [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_lodMaterial

###### public float m_lodRenderDistance

###### public float m_maxRenderDistance

###### public [RenderGroup.MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) m_lodMeshData

###### public [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMeshCombined1

###### public [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMeshCombined4

###### public [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMeshCombined8

###### public [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMeshCombined16

###### public [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_lodMaterialCombined

###### public [UnityEngine.Matrix4x4[]](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) m_lodTransforms

###### public [UnityEngine.Vector4[]](http://docs.unity3d.com/ScriptReference/Vector4.html) m_lodLightStates

###### public [UnityEngine.Color[]](http://docs.unity3d.com/ScriptReference/Color.html) m_lodColors

###### public int m_lodCount

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_lodMin

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_lodMax

###### public bool m_hasLodData

## Methods
###### protected void InitMeshInfo([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) size)

###### protected void DestroyMeshInfo()

###### public void RefreshLevelOfDetail([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) size)

###### public void InitMeshData([UnityEngine.Rect](http://docs.unity3d.com/ScriptReference/Rect.html) atlasRect, [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) rgbAtlas, [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) xysAtlas, [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) aciAtlas)

