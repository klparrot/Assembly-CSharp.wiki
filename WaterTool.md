# public class [WaterTool](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterTool)
**Base Class**: [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase)  

## Fields
###### public [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_levelMaterial

###### public [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_sourceMaterial

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_sourceMesh

###### public [Mode](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterTool.Mode) m_mode

###### public float m_capacity

###### public [CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_placementCursor

###### public [CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_dragCursor

###### public [CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_heightCursor

###### public [CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_sealevelCursor

###### private float m_height

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_mousePosition

###### private [Ray](http://docs.unity3d.com/ScriptReference/Ray.html) m_mouseRay

###### private float m_mouseRayLength

###### private [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_levelMaterial2

###### private [WaterSource](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterSource) m_tempSource

###### private [MaterialPropertyBlock](http://docs.unity3d.com/ScriptReference/MaterialPropertyBlock.html) m_propertyBlock

###### private int ID_Color

###### private int ID_Color2

###### private int ID_WaterLevel

###### private int m_dragIndex

###### private int m_heightIndex

###### private int m_dragHoverIndex

###### private int m_heightHoverIndex

###### private bool m_waitSimulationStep

###### private float m_waterLevel

###### private bool m_mouseRayValid

## Methods
###### protected void Awake()

###### protected void OnDestroy()

###### protected void OnToolGUI()

###### protected void OnEnable()

###### protected void OnDisable()

###### public void RenderGeometry([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void RenderOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void OnToolUpdate()

###### protected void OnToolLateUpdate()

###### private void DrawSource(ref [WaterSource](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterSource) source, bool temp, bool drag, bool height)

###### private IEnumerator PrimaryDown()

###### private IEnumerator PrimaryUp()

###### private IEnumerator SecondaryDown()

###### private void PlaceSource()

###### private void RemoveSource()

###### private bool RayCastSource(ref [WaterSource](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterSource) source, out float distance, out bool top, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position)

###### private bool RayCastSea(out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position)

###### private void ModifyHeight(ref [WaterSource](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterSource) source)

###### private void ModifyHeight()

###### public bool Overlap(int ignoreSource, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, uint rate)

###### public void SimulationStep()

