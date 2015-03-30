# [RenderGroup](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup)

## Fields
###### public int m_x

###### public int m_z

###### public int m_layersRendered

###### public int m_instanceMask

###### public [UnityEngine.Bounds](http://docs.unity3d.com/ScriptReference/Bounds.html) m_bounds

###### public [UnityEngine.Bounds](http://docs.unity3d.com/ScriptReference/Bounds.html) m_bounds2

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_position

###### public [UnityEngine.Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) m_matrix

###### public [RenderGroup.MeshLayer](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshLayer) m_layers

###### private [UnityEngine.Bounds](http://docs.unity3d.com/ScriptReference/Bounds.html) m_tempBounds

###### private bool m_boundsDirty

###### private bool m_boundsDirty2

## Methods
###### public void ReleaseGroup()

###### public void Refresh()

###### public bool Render([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void Render(int groupMask)

###### public void UpdateMesh([RenderGroup.MeshLayer](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshLayer) layer)

###### private void RenderMesh([RenderGroup.MeshLayer](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshLayer) layer)

###### public [RenderGroup.MeshLayer](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshLayer) GetLayer(int layerIndex)

###### public void SetAllLayersDirty()

###### public void SetLayerDataDirty(int layerIndex)

###### public void UpdateMeshData()

###### private bool UpdateMeshData([RenderGroup.MeshLayer](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshLayer) layer, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max)

