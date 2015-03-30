# public class [PropTool](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropTool)
**Base Class**: [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase)  

## Fields
###### public [PropInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo) m_prefab

###### public [Mode](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropTool.Mode) m_mode

###### public float m_brushSize

###### public float m_strength

###### public float m_angle

###### public [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_brush

###### public [CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_buildCursor

###### private [PropInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo) m_wasPrefab

###### private [PropInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo) m_propInfo

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_mousePosition

###### private [Ray](http://docs.unity3d.com/ScriptReference/Ray.html) m_mouseRay

###### private float m_mouseRayLength

###### private bool m_mouseLeftDown

###### private bool m_mouseRightDown

###### private [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) m_placementErrors

###### private bool m_angleChanged

###### private bool m_fixedHeight

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_cachedPosition

###### private float m_cachedAngle

###### private bool m_mouseRayValid

###### private [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) m_randomizer

## Methods
###### protected void Awake()

###### protected void OnToolGUI()

###### protected void OnEnable()

###### protected void OnDisable()

###### public void RenderGeometry([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void RenderOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public static void RenderOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [PropInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo) info, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float scale, float angle, [Color](http://docs.unity3d.com/ScriptReference/Color.html) color)

###### public static void CheckOverlayAlpha([PropInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo) info, float scale, ref float alpha)

###### protected void OnToolUpdate()

###### protected void OnToolLateUpdate()

###### private IEnumerator CreateProp()

###### public static void DispatchPlacementEffect([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, bool bulldozing)

###### private IEnumerator DeltaAngle(float delta)

###### private IEnumerator ToggleAngle()

###### public void SimulationStep()

###### private void ApplyBrush()

###### public [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) GetErrors()

