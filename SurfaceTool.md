# public class [SurfaceTool](https://github.com/cities-skylines/Assembly-CSharp/wiki/SurfaceTool)
**Base Class**: [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase)  

## Fields
###### public [Surface](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify.Surface) m_surface

###### private Vector3 m_startPosition

###### private Vector3 m_startDirection

###### private Vector3 m_mousePosition

###### private Vector3 m_mouseDirection

###### private Ray m_mouseRay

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

###### public void RenderOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void OnToolLateUpdate()

###### private IEnumerator BeginDrawing()

###### private IEnumerator BeginErasing()

###### private IEnumerator EndDrawing()

###### private IEnumerator EndErasing()

###### public void SimulationStep()

###### private void ApplyDrawing()

