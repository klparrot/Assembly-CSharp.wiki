# [OverlayEffect](https://github.com/cities-skylines/Assembly-CSharp/wiki/OverlayEffect)
**Base Class**: [UnityEngine.MonoBehaviour](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html)  

## Fields
###### public [ToolController](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolController) m_toolController

###### public [UnityEngine.Shader](http://docs.unity3d.com/ScriptReference/Shader.html) m_overlayShader

###### public [UnityEngine.Shader](http://docs.unity3d.com/ScriptReference/Shader.html) m_shapeShader

###### public [UnityEngine.Shader](http://docs.unity3d.com/ScriptReference/Shader.html) m_shapeShaderBlend

###### private [UndergroundView](https://github.com/cities-skylines/Assembly-CSharp/wiki/UndergroundView) m_undergroundView

###### private [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_overlayMaterial

###### private [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_shapeMaterial

###### private [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_shapeMaterialBlend

###### private [UnityEngine.RenderTexture](http://docs.unity3d.com/ScriptReference/RenderTexture.html) m_overlayRGBA

###### private [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_boxMesh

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

###### private void OnRenderImage([UnityEngine.RenderTexture](http://docs.unity3d.com/ScriptReference/RenderTexture.html) source, [UnityEngine.RenderTexture](http://docs.unity3d.com/ScriptReference/RenderTexture.html) destination)

###### private void CreateBoxMesh()

###### private static void CreateQuad(int[] triangles, ref int index, int a, int b, int c, int d)

###### public void DrawEffect([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) material, int pass, [UnityEngine.Bounds](http://docs.unity3d.com/ScriptReference/Bounds.html) bounds)

###### public void DrawQuad([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color, [ColossalFramework.Math.Quad3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Quad3) quad, float minY, float maxY, bool renderLimits, bool alphaBlend)

###### public void DrawQuad([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) texture, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color, [ColossalFramework.Math.Quad3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Quad3) quad, float minY, float maxY, bool renderLimits, bool alphaBlend)

###### public void DrawCircle([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) center, float size, float minY, float maxY, bool renderLimits, bool alphaBlend)

###### public void DrawSegment([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color, [ColossalFramework.Math.Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) segment, float size, float dashLen, float minY, float maxY, bool renderLimits, bool alphaBlend)

###### public void DrawSegment([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color, [ColossalFramework.Math.Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) segment1, [ColossalFramework.Math.Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) segment2, float size, float dashLen, float minY, float maxY, bool renderLimits, bool alphaBlend)

###### public void DrawBezier([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color, [ColossalFramework.Math.Bezier3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Bezier3) bezier, float size, float cutStart, float cutEnd, float minY, float maxY, bool renderLimits, bool alphaBlend)

