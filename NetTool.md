# [NetTool](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool)
**Base Class**: [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase)  

## Fields
###### public [NetTool.Mode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.Mode) m_mode

###### public bool m_snap

###### public [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) m_prefab

###### public [ColossalFramework.CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_placementCursor

###### public [ColossalFramework.CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_upgradeCursor

###### private NetTool.ControlPoint[] m_controlPoints

###### private NetTool.ControlPoint[] m_cachedControlPoints

###### private int m_controlPointCount

###### private int m_cachedControlPointCount

###### private [UnityEngine.Ray](http://docs.unity3d.com/ScriptReference/Ray.html) m_mouseRay

###### private float m_mouseRayLength

###### private bool m_mouseRayValid

###### private [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) m_buildErrors

###### private [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) m_cachedErrors

###### private ushort[] m_closeSegments

###### private int m_closeSegmentCount

###### private int m_elevation

###### private float m_lengthTimer

###### private bool m_lengthChanging

###### private bool m_upgrading

###### private bool m_switchingDir

###### private System.Collections.Generic.HashSet<ushort> m_upgradedSegments

###### private FastList<ushort> m_tempUpgraded

###### private int m_constructionCost

###### private int m_productionRate

###### private object m_cacheLock

###### private [BulldozeTool](https://github.com/cities-skylines/Assembly-CSharp/wiki/BulldozeTool) m_bulldozerTool

###### private [ColossalFramework.SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_buildElevationUp

###### private [ColossalFramework.SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_buildElevationDown

###### public static FastList<[NetTool.NodePosition](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.NodePosition)> m_nodePositionsMain

###### public static FastList<[NetTool.NodePosition](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.NodePosition)> m_nodePositionsSimulation

## Methods
###### protected void Awake()

###### protected void OnToolGUI()

###### protected void OnEnable()

###### protected void OnDisable()

###### public void RenderGeometry([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void RenderOverlay([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public static void RenderBulldozeNotification([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) segment)

###### public static void RenderOverlay([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) segment, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) importantColor, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) nonImportantColor)

###### public static void CheckOverlayAlpha(ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) segment, ref float alpha)

###### public static void CheckOverlayAlpha([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, ref float alpha)

###### protected void OnToolUpdate()

###### protected void OnToolLateUpdate()

###### public void PlayAudio([AudioManager.ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo)

###### private static void MoveMiddleNode(ref ushort node, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position)

###### private static void MoveEndNode(ref ushort node, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position)

###### private static bool SplitSegment(ushort segment, out ushort node, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position)

###### private static void TryMoveNode(ref ushort node, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction, [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) segmentInfo, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endPos)

###### private static [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) LerpPosition([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) refPos1, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) refPos2, float t, float snap)

###### private static bool CanAddSegment(ushort nodeID, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction, ulong[] collidingSegmentBuffer, ushort ignoreSegment)

###### private static bool CanAddNode(ushort segmentID, ushort nodeID, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction)

###### private static bool CanAddNode(ushort segmentID, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction, bool checkDirection, ulong[] collidingSegmentBuffer)

###### private static bool CheckStartAndEnd(ushort upgrading, ushort startSegment, ushort startNode, ushort endSegment, ushort endNode, ulong[] collidingSegmentBuffer)

###### private static [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) CanCreateSegment([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) segmentInfo, ushort startNode, ushort upgrading, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endPos, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startDir, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endDir, ulong[] collidingSegmentBuffer)

###### private static [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) CanCreateSegment(ushort segment, ushort endNode, ushort otherNode, [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info1, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startPos, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endPos, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startDir, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endDir, [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info2, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endPos2, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startDir2, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endDir2, ulong[] collidingSegmentBuffer)

###### private static [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) CanCreateSegment([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) segmentInfo, ushort startNode, ushort startSegment, ushort endNode, ushort endSegment, ushort upgrading, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startPos, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endPos, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startDir, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endDir, ulong[] collidingSegmentBuffer)

###### private System.Collections.Generic.IEnumerator<bool> CreateNode(bool switchDirection)

###### private System.Collections.IEnumerator CreateFailed()

###### private bool CreateNodeImpl(bool switchDirection)

###### private System.Collections.IEnumerator CancelNode()

###### private System.Collections.IEnumerator CancelUpgrading()

###### private System.Collections.Generic.IEnumerator<bool> ChangeElevation(int delta)

###### private float GetElevation([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info)

###### private static [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) TestNodeBuilding([BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction, ushort ignoreNode, ushort ignoreSegment, ushort ignoreBuilding, bool test, ulong[] collidingSegmentBuffer, ulong[] collidingBuildingBuffer)

###### private static void RenderNodeBuilding([BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction)

###### private static void RenderSegment([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startPosition, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endPosition, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startDirection, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endDirection, bool smoothStart, bool smoothEnd)

###### private static void RenderNode([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction)

###### private static ushort GetIgnoredBuilding([NetTool.ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) point)

###### private static [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) CheckNodeHeights([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, FastList<[NetTool.NodePosition](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.NodePosition)> nodeBuffer)

###### public static [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) CreateNode([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, [NetTool.ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) startPoint, [NetTool.ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) middlePoint, [NetTool.ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) endPoint, FastList<[NetTool.NodePosition](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.NodePosition)> nodeBuffer, int maxSegments, bool test, bool visualize, bool autoFix, bool needMoney, bool invert, bool switchDir, ushort relocateBuildingID, out ushort node, out ushort segment, out int cost, out int productionRate)

###### public static [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) CreateNode([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, [NetTool.ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) startPoint, [NetTool.ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) middlePoint, [NetTool.ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) endPoint, FastList<[NetTool.NodePosition](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.NodePosition)> nodeBuffer, int maxSegments, bool test, bool visualize, bool autoFix, bool needMoney, bool invert, bool switchDir, ushort relocateBuildingID, out ushort firstNode, out ushort lastNode, out ushort segment, out int cost, out int productionRate)

###### public static bool CheckCollidingSegments(ulong[] segmentMask, ulong[] buildingMask, ushort upgrading)

###### public static bool ReleaseNonImportantSegments(ulong[] segmentMask)

###### private static void CheckCollidingNode(ushort node, ulong[] segmentMask, ulong[] buildingMask)

###### public static void DispatchPlacementEffect([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startPos, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) middlePos1, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) middlePos2, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endPos, float halfWidth, bool bulldozing)

###### private void Snap([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) point, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) refPoint, float refAngle)

###### public static bool MakeControlPoint([UnityEngine.Ray](http://docs.unity3d.com/ScriptReference/Ray.html) ray, float rayLength, [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, bool ignoreTerrain, [NetNode.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode.Flags) ignoreNodeFlags, [NetSegment.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment.Flags) ignoreSegmentFlags, [Building.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building.Flags) ignoreBuildingFlags, float elevation, out [NetTool.ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) p)

###### public void SimulationStep()

###### public static [NetTool.ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) SnapDirection([NetTool.ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) newPoint, [NetTool.ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) oldPoint, [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, out bool success, out float minDistanceSq)

###### public [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) GetErrors()

