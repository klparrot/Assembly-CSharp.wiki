# [DecorationRenderer](https://github.com/cities-skylines/Assembly-CSharp/wiki/DecorationRenderer)
**Base Class**: [UnityEngine.MonoBehaviour](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html)  

## Fields
###### public [UnityEngine.RenderTexture](http://docs.unity3d.com/ScriptReference/RenderTexture.html) m_renderDiffuseTexture

###### public [UnityEngine.RenderTexture](http://docs.unity3d.com/ScriptReference/RenderTexture.html) m_renderXycaTexture

###### private [UnityEngine.Camera](http://docs.unity3d.com/ScriptReference/Camera.html) m_renderCamera

###### private [RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) m_cameraInfo

###### private [UnityEngine.Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) m_lastCameraRotation

###### private bool m_diffusePass

###### private int ID_TileRect

## Methods
###### private void Awake()

###### private void OnDestroy()

###### private void OnPostRender()

###### private void RenderDecorations([TerrainProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainProperties) properties, DecorationInfo[] decorations, [UnityEngine.Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) rotation, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) scale, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) tileRect, float offset, float tan)

###### public void BeginRendering([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

