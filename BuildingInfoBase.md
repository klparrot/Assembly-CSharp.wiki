# public class [BuildingInfoBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfoBase)
**Base Class**: [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo)  

## Fields
###### public [BuildingInfoGen](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfoGen) m_generatedInfo

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_overrideMainMesh

###### public [Renderer](http://docs.unity3d.com/ScriptReference/Renderer.html) m_overrideMainRenderer

###### public [GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) m_lodObject

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_mesh

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMesh

###### public [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_material

###### public [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_lodMaterial

###### public float m_minLodDistance

###### public float m_maxLodDistance

###### public [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) m_lodMeshData

###### public [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) m_lodMeshBase

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMeshCombined1

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMeshCombined4

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMeshCombined8

###### public [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_lodMaterialCombined

###### public [Matrix4x4[]](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) m_lodLocations

###### public [Vector4[]](http://docs.unity3d.com/ScriptReference/Vector4.html) m_lodStates

###### public [Vector4[]](http://docs.unity3d.com/ScriptReference/Vector4.html) m_lodObjectIndices

###### public [Color[]](http://docs.unity3d.com/ScriptReference/Color.html) m_lodColors

###### public int m_lodCount

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_lodMin

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_lodMax

###### public [Texture](http://docs.unity3d.com/ScriptReference/Texture.html) m_lodHeightMap

###### public [Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) m_lodHeightMapping

###### public [Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) m_lodSurfaceMapping

###### public bool m_hasLodData

###### public bool m_noBase

###### public bool m_requireHeightMap

## Methods
###### protected void InitMeshInfo([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) size)

###### protected void DestroyMeshInfo()

###### public void RefreshLevelOfDetail([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) size)

###### public void InitMeshData([Rect](http://docs.unity3d.com/ScriptReference/Rect.html) atlasRect, [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) rgbAtlas, [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) xysAtlas, [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) aciAtlas)

