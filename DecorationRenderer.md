# public class [DecorationRenderer](https://github.com/cities-skylines/Assembly-CSharp/wiki/DecorationRenderer)
**Base Class**: MonoBehaviour  

## Fields
###### public RenderTexture m_renderDiffuseTexture

###### public RenderTexture m_renderXycaTexture

###### private Camera m_renderCamera

###### private [CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) m_cameraInfo

###### private Quaternion m_lastCameraRotation

###### private bool m_diffusePass

###### private int ID_TileRect

## Methods
###### private void Awake()

###### private void OnDestroy()

###### private void OnPostRender()

###### private void RenderDecorations([TerrainProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainProperties) properties, [DecorationInfo[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/DecorationInfo) decorations, Quaternion rotation, Vector3 scale, Vector3 position, Vector4 tileRect, float offset, float tan)

###### public void BeginRendering([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

