# public class [RenderGroup](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup)

## Fields
###### public int m_x

###### public int m_z

###### public int m_layersRendered

###### public int m_instanceMask

###### public Bounds m_bounds

###### public Bounds m_bounds2

###### public Vector3 m_position

###### public Matrix4x4 m_matrix

###### public [MeshLayer](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshLayer) m_layers

###### private Bounds m_tempBounds

###### private bool m_boundsDirty

###### private bool m_boundsDirty2

## Constructors
###### public RenderGroup(int x, int z)

## Methods
###### public void ReleaseGroup()

###### public void Refresh()

###### public bool Render([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void Render(int groupMask)

###### public void UpdateMesh([MeshLayer](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshLayer) layer)

###### private void RenderMesh([MeshLayer](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshLayer) layer)

###### public [MeshLayer](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshLayer) GetLayer(int layerIndex)

###### public void SetAllLayersDirty()

###### public void SetLayerDataDirty(int layerIndex)

###### public void UpdateMeshData()

###### private bool UpdateMeshData([MeshLayer](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshLayer) layer, ref Vector3 min, ref Vector3 max)

