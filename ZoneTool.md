# [ZoneTool](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneTool)
**Base Class**: [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase)  

## Fields
###### public [ZoneTool.Mode](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneTool.Mode) m_mode

###### public [ItemClass.Zone](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Zone) m_zone

###### public float m_brushSize

###### public ColossalFramework.CursorInfo[] m_zoneCursors

###### private [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_startPosition

###### private [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_startDirection

###### private [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_mousePosition

###### private [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_mouseDirection

###### private [UnityEngine.Ray](http://docs.unity3d.com/ScriptReference/Ray.html) m_mouseRay

###### private float m_mouseRayLength

###### private [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_cameraDirection

###### private bool m_zoning

###### private bool m_dezoning

###### private bool m_validPosition

###### private ushort[] m_closeSegments

###### private int m_closeSegmentCount

###### private ulong[] m_fillBuffer1

###### private ulong[] m_fillBuffer2

###### private ulong[] m_fillBuffer3

###### private FastList<[ZoneTool.FillPos](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneTool.FillPos)> m_fillPositions

###### private bool m_mouseRayValid

###### private object m_dataLock

## Methods
###### protected void Awake()

###### protected void OnToolGUI()

###### protected void OnEnable()

###### protected void OnDisable()

###### public void RenderOverlay([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void OnToolUpdate()

###### protected void OnToolLateUpdate()

###### private System.Collections.IEnumerator BeginZoning()

###### private System.Collections.IEnumerator BeginDezoning()

###### private System.Collections.IEnumerator EndZoning(bool applyChanges)

###### private System.Collections.IEnumerator EndDezoning(bool applyChanges)

###### private void Snap(ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) point, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction, ref [ItemClass.Zone](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Zone) zone, ref bool occupied1, ref bool occupied2, ref [ZoneBlock](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneBlock) block)

###### public void SimulationStep()

###### private bool CalculateFillBuffer([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction, [ItemClass.Zone](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Zone) requiredZone, bool occupied1, bool occupied2)

###### private void CalculateFillBuffer([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction, float angle, ushort blockIndex, ref [ZoneBlock](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneBlock) block, [ItemClass.Zone](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Zone) requiredZone, bool occupied1, bool occupied2)

###### private void ApplyFill()

###### private bool ApplyFillBuffer([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction, float angle, ushort blockIndex, ref [ZoneBlock](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneBlock) block)

###### private void ApplyZoning()

###### private bool ApplyZoning(ushort blockIndex, ref [ZoneBlock](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneBlock) data, [ColossalFramework.Math.Quad2](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Quad2) quad2)

###### private void UsedZone([ItemClass.Zone](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Zone) zone)

###### private void ApplyBrush(ushort blockIndex, ref [ZoneBlock](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneBlock) data, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float brushRadius)

###### private void ApplyBrush()

