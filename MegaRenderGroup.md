# public class [MegaRenderGroup](https://github.com/cities-skylines/Assembly-CSharp/wiki/MegaRenderGroup)

## Fields
###### public int m_x

###### public int m_z

###### public int m_layersRendered1

###### public int m_layersRendered2

###### public int m_instanceMask

###### public int m_groupMask

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_position

###### public [Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) m_matrix

###### public [MeshLayer](https://github.com/cities-skylines/Assembly-CSharp/wiki/MegaRenderGroup.MeshLayer) m_layers

## Constructors
###### public MegaRenderGroup(int x, int z)

## Methods
###### public void ReleaseGroup()

###### public void Refresh()

###### public void Render()

###### public void SetAllLayersDirty()

###### public void SetLayerDirty(int layerIndex)

###### private void UpdateMesh([MeshLayer](https://github.com/cities-skylines/Assembly-CSharp/wiki/MegaRenderGroup.MeshLayer) layer)

###### private void RenderMesh([MeshLayer](https://github.com/cities-skylines/Assembly-CSharp/wiki/MegaRenderGroup.MeshLayer) layer)

