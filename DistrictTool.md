# [DistrictTool](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictTool)
**Base Class**: [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase)  

## Fields
###### public [DistrictTool.Mode](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictTool.Mode) m_mode

###### public [DistrictPolicies.Policies](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Policies) m_specialization

###### public float m_brushSize

###### public [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_brush

###### public [ColossalFramework.CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_paintCursor

###### public [ColossalFramework.CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_eraseCursor

###### public [ColossalFramework.CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_oilSpecializationCursor

###### public [ColossalFramework.CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_oreSpecializationCursor

###### public [ColossalFramework.CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_farmingSpecializationCursor

###### public [ColossalFramework.CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_forestSpecializationCursor

###### public [ColossalFramework.CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_genericSpecializationCursor

###### private byte m_district

###### private [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_mousePosition

###### private [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_lastPaintPosition

###### private [UnityEngine.Ray](http://docs.unity3d.com/ScriptReference/Ray.html) m_mouseRay

###### private float m_mouseRayLength

###### private bool m_painting

###### private bool m_erasing

###### private bool m_mouseRayValid

###### private [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) m_errors

## Methods
###### protected void Awake()

###### protected void OnToolGUI()

###### protected void OnEnable()

###### protected void OnDisable()

###### protected void OnToolUpdate()

###### protected void OnToolLateUpdate()

###### private System.Collections.IEnumerator SetSpecialization(bool value, [DistrictPolicies.Policies](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Policies) policy)

###### private System.Collections.IEnumerator ResetSpecialization()

###### private System.Collections.IEnumerator CheckDistricts()

###### private System.Collections.IEnumerator StartPaintDistrict()

###### private System.Collections.IEnumerator StopPaintingDistrict()

###### private System.Collections.IEnumerator StartErasingDistrict()

###### private System.Collections.IEnumerator StopErasingDistrict()

###### private System.Collections.IEnumerator SelectDistrict()

###### public void SimulationStep()

###### private void ApplyBrush(byte district)

###### private bool ForceDistrictAlpha(int x, int z, byte district, int min, int max)

###### private bool SetDistrictAlpha(int x, int z, byte district, int min, int max)

###### private void Normalize(ref [DistrictManager.Cell](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictManager.Cell) cell, int ignoreIndex)

###### private void CheckNeighbourCells(int x, int z, byte district, out int min, out int max)

###### private int GetAlpha(ref [DistrictManager.Cell](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictManager.Cell) cell, byte district)

###### public [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) GetErrors()

