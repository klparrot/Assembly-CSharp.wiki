# public class [DecorationRenderer](https://github.com/cities-skylines/Assembly-CSharp/wiki/DecorationRenderer)
**Base Class**: [MonoBehaviour](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html)  

## Fields
###### public [RenderTexture](http://docs.unity3d.com/ScriptReference/RenderTexture.html) m_renderDiffuseTexture

###### public [RenderTexture](http://docs.unity3d.com/ScriptReference/RenderTexture.html) m_renderXycaTexture

###### private [Camera](http://docs.unity3d.com/ScriptReference/Camera.html) m_renderCamera

###### private [CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) m_cameraInfo

###### private [Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) m_lastCameraRotation

###### private bool m_diffusePass

###### private int ID_TileRect

## Methods
###### private void Awake()

###### private void OnDestroy()

###### private void OnPostRender()

###### private void RenderDecorations([TerrainProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainProperties) properties, [DecorationInfo[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/DecorationInfo) decorations, [Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) rotation, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) scale, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) tileRect, float offset, float tan)

###### public void BeginRendering([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

