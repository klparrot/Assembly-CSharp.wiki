# public class [TransportTool](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportTool)
**Base Class**: [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase)  

## Fields
###### public [TransportInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportInfo) m_prefab

###### private [Mode](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportTool.Mode) m_mode

###### private ushort m_line

###### private [Ray](http://docs.unity3d.com/ScriptReference/Ray.html) m_mouseRay

###### private float m_mouseRayLength

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_hitPosition

###### private bool m_fixedPlatform

###### private ushort m_tempLine

###### private ushort m_lastEditLine

###### private int m_lastMoveIndex

###### private int m_lastAddIndex

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_lastMovePos

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_lastAddPos

###### private int m_hoverStopIndex

###### private int m_hoverSegmentIndex

###### private [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) m_errors

## Methods
###### protected void Awake()

###### protected void OnDestroy()

###### protected void OnToolGUI()

###### protected void OnEnable()

###### protected void OnDisable()

###### public void RenderOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### private static void RenderOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ushort line, int stopIndex, int segmentIndex, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position)

###### protected void OnToolUpdate()

###### protected void OnToolLateUpdate()

###### private IEnumerator NewLine()

###### private IEnumerator RemoveStop()

###### private IEnumerator AddStop()

###### private IEnumerator\<bool\> MoveStop(bool applyChanges)

###### private IEnumerator CancelPrevStop()

###### private IEnumerator CancelMoveStop()

###### private IEnumerator DisableTool()

###### public void SimulationStep()

###### private bool CanMoveStop([TransportInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportInfo) info, ushort sourceLine, int moveIndex, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) movePos)

###### private bool CanAddStop([TransportInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportInfo) info, ushort sourceLine, int addIndex, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) addPos)

###### private bool EnsureTempLine([TransportInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportInfo) info, ushort sourceLine, int moveIndex, int addIndex, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) addPos, bool fixedPlatform)

###### private void SetEditLine(ushort line, bool forceRefresh)

###### private bool GetStopPosition([TransportInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportInfo) info, ushort segment, ushort building, ushort firstStop, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) hitPos, out bool fixedPlatform)

###### public [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) GetErrors()

