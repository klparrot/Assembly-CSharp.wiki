# public class [ZoneTool](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneTool)
**Base Class**: [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase)  

## Fields
###### public [Mode](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneTool.Mode) m_mode

###### public [Zone](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Zone) m_zone

###### public float m_brushSize

###### public [CursorInfo[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_zoneCursors

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_startPosition

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_startDirection

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_mousePosition

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_mouseDirection

###### private [Ray](http://docs.unity3d.com/ScriptReference/Ray.html) m_mouseRay

###### private float m_mouseRayLength

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_cameraDirection

###### private bool m_zoning

###### private bool m_dezoning

###### private bool m_validPosition

###### private ushort[] m_closeSegments

###### private int m_closeSegmentCount

###### private ulong[] m_fillBuffer1

###### private ulong[] m_fillBuffer2

###### private ulong[] m_fillBuffer3

###### private [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[FillPos](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneTool.FillPos)\> m_fillPositions

###### private bool m_mouseRayValid

###### private object m_dataLock

## Methods
###### protected void Awake()

###### protected void OnToolGUI()

###### protected void OnEnable()

###### protected void OnDisable()

###### public void RenderOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void OnToolUpdate()

###### protected void OnToolLateUpdate()

###### private IEnumerator BeginZoning()

###### private IEnumerator BeginDezoning()

###### private IEnumerator EndZoning(bool applyChanges)

###### private IEnumerator EndDezoning(bool applyChanges)

###### private void Snap(ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) point, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction, ref [Zone](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Zone) zone, ref bool occupied1, ref bool occupied2, ref [ZoneBlock](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneBlock) block)

###### public void SimulationStep()

###### private bool CalculateFillBuffer([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction, [Zone](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Zone) requiredZone, bool occupied1, bool occupied2)

###### private void CalculateFillBuffer([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction, float angle, ushort blockIndex, ref [ZoneBlock](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneBlock) block, [Zone](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Zone) requiredZone, bool occupied1, bool occupied2)

###### private void ApplyFill()

###### private bool ApplyFillBuffer([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction, float angle, ushort blockIndex, ref [ZoneBlock](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneBlock) block)

###### private void ApplyZoning()

###### private bool ApplyZoning(ushort blockIndex, ref [ZoneBlock](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneBlock) data, [Quad2](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Quad2) quad2)

###### private void UsedZone([Zone](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Zone) zone)

###### private void ApplyBrush(ushort blockIndex, ref [ZoneBlock](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZoneBlock) data, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float brushRadius)

###### private void ApplyBrush()

