# public class [VehicleInfoBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfoBase)
**Base Class**: [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo)  

## Fields
###### public [VehicleInfoGen](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfoGen) m_generatedInfo

###### public [GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) m_lodObject

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_mesh

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMesh

###### public [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_material

###### public [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_lodMaterial

###### public float m_lodRenderDistance

###### public float m_maxRenderDistance

###### public [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) m_lodMeshData

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMeshCombined1

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMeshCombined4

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMeshCombined8

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMeshCombined16

###### public [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_lodMaterialCombined

###### public [Matrix4x4[]](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) m_lodTransforms

###### public [Vector4[]](http://docs.unity3d.com/ScriptReference/Vector4.html) m_lodLightStates

###### public [Color[]](http://docs.unity3d.com/ScriptReference/Color.html) m_lodColors

###### public int m_lodCount

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_lodMin

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_lodMax

###### public bool m_hasLodData

## Methods
###### protected void InitMeshInfo([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) size)

###### protected void DestroyMeshInfo()

###### public void RefreshLevelOfDetail([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) size)

###### public void InitMeshData([Rect](http://docs.unity3d.com/ScriptReference/Rect.html) atlasRect, [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) rgbAtlas, [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) xysAtlas, [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) aciAtlas)

