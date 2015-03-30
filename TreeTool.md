# public class [TreeTool](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeTool)
**Base Class**: [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase)  

## Fields
###### public [TreeInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeInfo) m_prefab

###### public [Mode](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeTool.Mode) m_mode

###### public float m_brushSize

###### public float m_strength

###### public [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_brush

###### public [CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_buildCursor

###### private [TreeInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeInfo) m_wasPrefab

###### private [TreeInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeInfo) m_treeInfo

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_mousePosition

###### private [Ray](http://docs.unity3d.com/ScriptReference/Ray.html) m_mouseRay

###### private float m_mouseRayLength

###### private bool m_mouseLeftDown

###### private bool m_mouseRightDown

###### private [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) m_placementErrors

###### private bool m_fixedHeight

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_cachedPosition

###### private bool m_mouseRayValid

###### private [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) m_randomizer

## Methods
###### protected void Awake()

###### protected void OnToolGUI()

###### protected void OnEnable()

###### protected void OnDisable()

###### public void RenderGeometry([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void RenderOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public static void RenderOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [TreeInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeInfo) info, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float scale, [Color](http://docs.unity3d.com/ScriptReference/Color.html) color)

###### public static void CheckOverlayAlpha([TreeInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeInfo) info, float scale, ref float alpha)

###### protected void OnToolUpdate()

###### protected void OnToolLateUpdate()

###### private IEnumerator CreateTree()

###### public static void DispatchPlacementEffect([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, bool bulldozing)

###### public void SimulationStep()

###### private void ApplyBrush()

###### public [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) GetErrors()

