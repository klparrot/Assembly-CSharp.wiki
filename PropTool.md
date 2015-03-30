# [PropTool](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropTool)
**Base Class**: [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase)  

## Fields
###### public [PropInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo) m_prefab

###### public [PropTool.Mode](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropTool.Mode) m_mode

###### public float m_brushSize

###### public float m_strength

###### public float m_angle

###### public [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_brush

###### public [ColossalFramework.CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_buildCursor

###### private [PropInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo) m_wasPrefab

###### private [PropInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo) m_propInfo

###### private [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_mousePosition

###### private [UnityEngine.Ray](http://docs.unity3d.com/ScriptReference/Ray.html) m_mouseRay

###### private float m_mouseRayLength

###### private bool m_mouseLeftDown

###### private bool m_mouseRightDown

###### private [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) m_placementErrors

###### private bool m_angleChanged

###### private bool m_fixedHeight

###### private [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_cachedPosition

###### private float m_cachedAngle

###### private bool m_mouseRayValid

###### private [ColossalFramework.Math.Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) m_randomizer

## Methods
###### protected void Awake()

###### protected void OnToolGUI()

###### protected void OnEnable()

###### protected void OnDisable()

###### public void RenderGeometry([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void RenderOverlay([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public static void RenderOverlay([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [PropInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo) info, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float scale, float angle, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color)

###### public static void CheckOverlayAlpha([PropInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo) info, float scale, ref float alpha)

###### protected void OnToolUpdate()

###### protected void OnToolLateUpdate()

###### private System.Collections.IEnumerator CreateProp()

###### public static void DispatchPlacementEffect([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, bool bulldozing)

###### private System.Collections.IEnumerator DeltaAngle(float delta)

###### private System.Collections.IEnumerator ToggleAngle()

###### public void SimulationStep()

###### private void ApplyBrush()

###### public [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) GetErrors()

