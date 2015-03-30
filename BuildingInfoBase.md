# [BuildingInfoBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfoBase)
**Base Class**: [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo)  

## Fields
###### public [BuildingInfoGen](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfoGen) m_generatedInfo

###### public [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_overrideMainMesh

###### public [UnityEngine.Renderer](http://docs.unity3d.com/ScriptReference/Renderer.html) m_overrideMainRenderer

###### public [UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) m_lodObject

###### public [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_mesh

###### public [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMesh

###### public [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_material

###### public [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_lodMaterial

###### public float m_minLodDistance

###### public float m_maxLodDistance

###### public [RenderGroup.MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) m_lodMeshData

###### public [RenderGroup.MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) m_lodMeshBase

###### public [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMeshCombined1

###### public [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMeshCombined4

###### public [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lodMeshCombined8

###### public [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_lodMaterialCombined

###### public [UnityEngine.Matrix4x4[]](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) m_lodLocations

###### public [UnityEngine.Vector4[]](http://docs.unity3d.com/ScriptReference/Vector4.html) m_lodStates

###### public [UnityEngine.Vector4[]](http://docs.unity3d.com/ScriptReference/Vector4.html) m_lodObjectIndices

###### public [UnityEngine.Color[]](http://docs.unity3d.com/ScriptReference/Color.html) m_lodColors

###### public int m_lodCount

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_lodMin

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_lodMax

###### public [UnityEngine.Texture](http://docs.unity3d.com/ScriptReference/Texture.html) m_lodHeightMap

###### public [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) m_lodHeightMapping

###### public [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) m_lodSurfaceMapping

###### public bool m_hasLodData

###### public bool m_noBase

###### public bool m_requireHeightMap

## Methods
###### protected void InitMeshInfo([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) size)

###### protected void DestroyMeshInfo()

###### public void RefreshLevelOfDetail([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) size)

###### public void InitMeshData([UnityEngine.Rect](http://docs.unity3d.com/ScriptReference/Rect.html) atlasRect, [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) rgbAtlas, [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) xysAtlas, [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) aciAtlas)

