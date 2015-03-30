# public class [OverlayEffect](https://github.com/cities-skylines/Assembly-CSharp/wiki/OverlayEffect)
**Base Class**: MonoBehaviour  

## Fields
###### public [ToolController](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolController) m_toolController

###### public Shader m_overlayShader

###### public Shader m_shapeShader

###### public Shader m_shapeShaderBlend

###### private [UndergroundView](https://github.com/cities-skylines/Assembly-CSharp/wiki/UndergroundView) m_undergroundView

###### private Material m_overlayMaterial

###### private Material m_shapeMaterial

###### private Material m_shapeMaterialBlend

###### private RenderTexture m_overlayRGBA

###### private Mesh m_boxMesh

###### private int ID_UndergroundTexture

###### private int ID_UndergroundUVScale

###### private int ID_OverlayTexture

###### private int ID_CornersAC

###### private int ID_CornersBD

###### private int ID_CenterPos

###### private int ID_Start01

###### private int ID_End01

###### private int ID_PointX

###### private int ID_PointZ

###### private int ID_CutStart

###### private int ID_CutEnd

###### private int ID_Size

###### private int ID_LimitsY

## Methods
###### private void OnEnable()

###### private void OnDisable()

###### private void OnPostRender()

###### private void OnRenderImage(RenderTexture source, RenderTexture destination)

###### private void CreateBoxMesh()

###### private static void CreateQuad(int[] triangles, ref int index, int a, int b, int c, int d)

###### public void DrawEffect([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, Material material, int pass, Bounds bounds)

###### public void DrawQuad([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, Color color, [Quad3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Quad3) quad, float minY, float maxY, bool renderLimits, bool alphaBlend)

###### public void DrawQuad([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, Texture2D texture, Color color, [Quad3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Quad3) quad, float minY, float maxY, bool renderLimits, bool alphaBlend)

###### public void DrawCircle([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, Color color, Vector3 center, float size, float minY, float maxY, bool renderLimits, bool alphaBlend)

###### public void DrawSegment([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, Color color, [Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) segment, float size, float dashLen, float minY, float maxY, bool renderLimits, bool alphaBlend)

###### public void DrawSegment([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, Color color, [Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) segment1, [Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) segment2, float size, float dashLen, float minY, float maxY, bool renderLimits, bool alphaBlend)

###### public void DrawBezier([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, Color color, [Bezier3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Bezier3) bezier, float size, float cutStart, float cutEnd, float minY, float maxY, bool renderLimits, bool alphaBlend)

