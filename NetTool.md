# public class [NetTool](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool)
**Base Class**: [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase)  

## Fields
###### public [Mode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.Mode) m_mode

###### public bool m_snap

###### public [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) m_prefab

###### public [CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_placementCursor

###### public [CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_upgradeCursor

###### private [ControlPoint[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) m_controlPoints

###### private [ControlPoint[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) m_cachedControlPoints

###### private int m_controlPointCount

###### private int m_cachedControlPointCount

###### private [Ray](http://docs.unity3d.com/ScriptReference/Ray.html) m_mouseRay

###### private float m_mouseRayLength

###### private bool m_mouseRayValid

###### private [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) m_buildErrors

###### private [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) m_cachedErrors

###### private ushort[] m_closeSegments

###### private int m_closeSegmentCount

###### private int m_elevation

###### private float m_lengthTimer

###### private bool m_lengthChanging

###### private bool m_upgrading

###### private bool m_switchingDir

###### private HashSet\<ushort\> m_upgradedSegments

###### private [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<ushort\> m_tempUpgraded

###### private int m_constructionCost

###### private int m_productionRate

###### private object m_cacheLock

###### private [BulldozeTool](https://github.com/cities-skylines/Assembly-CSharp/wiki/BulldozeTool) m_bulldozerTool

###### private [SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_buildElevationUp

###### private [SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_buildElevationDown

###### public static [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[NodePosition](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.NodePosition)\> m_nodePositionsMain

###### public static [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[NodePosition](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.NodePosition)\> m_nodePositionsSimulation

## Constructors
###### static NetTool()

## Methods
###### protected void Awake()

###### protected void OnToolGUI()

###### protected void OnEnable()

###### protected void OnDisable()

###### public void RenderGeometry([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void RenderOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public static void RenderBulldozeNotification([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) segment)

###### public static void RenderOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) segment, [Color](http://docs.unity3d.com/ScriptReference/Color.html) importantColor, [Color](http://docs.unity3d.com/ScriptReference/Color.html) nonImportantColor)

###### public static void CheckOverlayAlpha(ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) segment, ref float alpha)

###### public static void CheckOverlayAlpha([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, ref float alpha)

###### protected void OnToolUpdate()

###### protected void OnToolLateUpdate()

###### public void PlayAudio([ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo)

###### private static void MoveMiddleNode(ref ushort node, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position)

###### private static void MoveEndNode(ref ushort node, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position)

###### private static bool SplitSegment(ushort segment, out ushort node, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position)

###### private static void TryMoveNode(ref ushort node, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction, [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) segmentInfo, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endPos)

###### private static [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) LerpPosition([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) refPos1, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) refPos2, float t, float snap)

###### private static bool CanAddSegment(ushort nodeID, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction, ulong[] collidingSegmentBuffer, ushort ignoreSegment)

###### private static bool CanAddNode(ushort segmentID, ushort nodeID, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction)

###### private static bool CanAddNode(ushort segmentID, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction, bool checkDirection, ulong[] collidingSegmentBuffer)

###### private static bool CheckStartAndEnd(ushort upgrading, ushort startSegment, ushort startNode, ushort endSegment, ushort endNode, ulong[] collidingSegmentBuffer)

###### private static [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) CanCreateSegment([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) segmentInfo, ushort startNode, ushort upgrading, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endPos, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startDir, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endDir, ulong[] collidingSegmentBuffer)

###### private static [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) CanCreateSegment(ushort segment, ushort endNode, ushort otherNode, [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info1, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startPos, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endPos, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startDir, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endDir, [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info2, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endPos2, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startDir2, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endDir2, ulong[] collidingSegmentBuffer)

###### private static [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) CanCreateSegment([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) segmentInfo, ushort startNode, ushort startSegment, ushort endNode, ushort endSegment, ushort upgrading, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startPos, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endPos, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startDir, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endDir, ulong[] collidingSegmentBuffer)

###### private IEnumerator\<bool\> CreateNode(bool switchDirection)

###### private IEnumerator CreateFailed()

###### private bool CreateNodeImpl(bool switchDirection)

###### private IEnumerator CancelNode()

###### private IEnumerator CancelUpgrading()

###### private IEnumerator\<bool\> ChangeElevation(int delta)

###### private float GetElevation([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info)

###### private static [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) TestNodeBuilding([BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction, ushort ignoreNode, ushort ignoreSegment, ushort ignoreBuilding, bool test, ulong[] collidingSegmentBuffer, ulong[] collidingBuildingBuffer)

###### private static void RenderNodeBuilding([BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction)

###### private static void RenderSegment([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startPosition, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endPosition, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startDirection, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endDirection, bool smoothStart, bool smoothEnd)

###### private static void RenderNode([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction)

###### private static ushort GetIgnoredBuilding([ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) point)

###### private static [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) CheckNodeHeights([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[NodePosition](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.NodePosition)\> nodeBuffer)

###### public static [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) CreateNode([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, [ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) startPoint, [ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) middlePoint, [ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) endPoint, [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[NodePosition](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.NodePosition)\> nodeBuffer, int maxSegments, bool test, bool visualize, bool autoFix, bool needMoney, bool invert, bool switchDir, ushort relocateBuildingID, out ushort node, out ushort segment, out int cost, out int productionRate)

###### public static [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) CreateNode([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, [ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) startPoint, [ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) middlePoint, [ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) endPoint, [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[NodePosition](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.NodePosition)\> nodeBuffer, int maxSegments, bool test, bool visualize, bool autoFix, bool needMoney, bool invert, bool switchDir, ushort relocateBuildingID, out ushort firstNode, out ushort lastNode, out ushort segment, out int cost, out int productionRate)

###### public static bool CheckCollidingSegments(ulong[] segmentMask, ulong[] buildingMask, ushort upgrading)

###### public static bool ReleaseNonImportantSegments(ulong[] segmentMask)

###### private static void CheckCollidingNode(ushort node, ulong[] segmentMask, ulong[] buildingMask)

###### public static void DispatchPlacementEffect([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startPos, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) middlePos1, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) middlePos2, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endPos, float halfWidth, bool bulldozing)

###### private void Snap([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) point, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) refPoint, float refAngle)

###### public static bool MakeControlPoint([Ray](http://docs.unity3d.com/ScriptReference/Ray.html) ray, float rayLength, [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, bool ignoreTerrain, [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode.Flags) ignoreNodeFlags, [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment.Flags) ignoreSegmentFlags, [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building.Flags) ignoreBuildingFlags, float elevation, out [ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) p)

###### public void SimulationStep()

###### public static [ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) SnapDirection([ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) newPoint, [ControlPoint](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTool.ControlPoint) oldPoint, [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, out bool success, out float minDistanceSq)

###### public [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) GetErrors()

