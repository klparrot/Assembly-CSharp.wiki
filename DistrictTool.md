# public class [DistrictTool](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictTool)
**Base Class**: [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase)  

## Fields
###### public [Mode](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictTool.Mode) m_mode

###### public [Policies](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Policies) m_specialization

###### public float m_brushSize

###### public [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_brush

###### public [CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_paintCursor

###### public [CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_eraseCursor

###### public [CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_oilSpecializationCursor

###### public [CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_oreSpecializationCursor

###### public [CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_farmingSpecializationCursor

###### public [CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_forestSpecializationCursor

###### public [CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_genericSpecializationCursor

###### private byte m_district

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_mousePosition

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_lastPaintPosition

###### private [Ray](http://docs.unity3d.com/ScriptReference/Ray.html) m_mouseRay

###### private float m_mouseRayLength

###### private bool m_painting

###### private bool m_erasing

###### private bool m_mouseRayValid

###### private [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) m_errors

## Methods
###### protected void Awake()

###### protected void OnToolGUI()

###### protected void OnEnable()

###### protected void OnDisable()

###### protected void OnToolUpdate()

###### protected void OnToolLateUpdate()

###### private IEnumerator SetSpecialization(bool value, [Policies](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Policies) policy)

###### private IEnumerator ResetSpecialization()

###### private IEnumerator CheckDistricts()

###### private IEnumerator StartPaintDistrict()

###### private IEnumerator StopPaintingDistrict()

###### private IEnumerator StartErasingDistrict()

###### private IEnumerator StopErasingDistrict()

###### private IEnumerator SelectDistrict()

###### public void SimulationStep()

###### private void ApplyBrush(byte district)

###### private bool ForceDistrictAlpha(int x, int z, byte district, int min, int max)

###### private bool SetDistrictAlpha(int x, int z, byte district, int min, int max)

###### private void Normalize(ref [Cell](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictManager.Cell) cell, int ignoreIndex)

###### private void CheckNeighbourCells(int x, int z, byte district, out int min, out int max)

###### private int GetAlpha(ref [Cell](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictManager.Cell) cell, byte district)

###### public [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) GetErrors()

