# [SurfaceTool](https://github.com/cities-skylines/Assembly-CSharp/wiki/SurfaceTool)
**Base Class**: [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase)  

## Fields
###### public [TerrainModify.Surface](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify.Surface) m_surface

###### private [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_startPosition

###### private [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_startDirection

###### private [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_mousePosition

###### private [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_mouseDirection

###### private [UnityEngine.Ray](http://docs.unity3d.com/ScriptReference/Ray.html) m_mouseRay

###### private float m_mouseRayLength

###### private bool m_drawing

###### private bool m_erasing

###### private bool m_validPosition

###### private bool m_mouseRayValid

## Methods
###### protected void Awake()

###### protected void OnToolGUI()

###### protected void OnEnable()

###### protected void OnDisable()

###### public void RenderOverlay([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void OnToolLateUpdate()

###### private System.Collections.IEnumerator BeginDrawing()

###### private System.Collections.IEnumerator BeginErasing()

###### private System.Collections.IEnumerator EndDrawing()

###### private System.Collections.IEnumerator EndErasing()

###### public void SimulationStep()

###### private void ApplyDrawing()

