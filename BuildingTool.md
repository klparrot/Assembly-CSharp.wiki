# public class [BuildingTool](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingTool)
**Base Class**: [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase)  

## Fields
###### public [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) m_prefab

###### public float m_angle

###### public int m_relocate

###### public [CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_buildCursor

###### private [Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) m_connectionSegment

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_mousePosition

###### private float m_mouseAngle

###### private [Ray](http://docs.unity3d.com/ScriptReference/Ray.html) m_mouseRay

###### private float m_mouseRayLength

###### private [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) m_placementErrors

###### private [Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) m_cachedSegment

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_cachedPosition

###### private float m_cachedAngle

###### private int m_productionRate

###### private int m_constructionCost

###### private bool m_angleChanged

###### private bool m_mouseRayValid

###### private [RelocateCompleted](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingTool.RelocateCompleted) m_relocateCompleted

## Methods
###### protected void Awake()

###### protected void OnDestroy()

###### protected void OnToolGUI()

###### protected void OnEnable()

###### protected void OnDisable()

###### public void RenderGeometry([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void RenderOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public static void RenderGeometry([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info, int length, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float angle, bool radius)

###### private static [Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) GetIcon([Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/NaturalResourceManager.Resource) resource)

###### private static [Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) GetIcon([Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resource)

###### public static void RenderOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info, int length, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float angle, [Color](http://docs.unity3d.com/ScriptReference/Color.html) color, bool radius)

###### public static void RenderBulldozeNotification([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) building)

###### public static void RenderOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) building, [Color](http://docs.unity3d.com/ScriptReference/Color.html) importantColor, [Color](http://docs.unity3d.com/ScriptReference/Color.html) nonImportantColor)

###### public static void CheckOverlayAlpha(ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) building, ref float alpha)

###### public static void CheckOverlayAlpha([BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info, ref float alpha)

###### protected void OnToolUpdate()

###### protected void OnToolLateUpdate()

###### public void CancelRelocate()

###### private IEnumerator CreateBuilding()

###### private IEnumerator DeltaAngle(float delta)

###### private IEnumerator ToggleAngle()

###### public static void DispatchPlacementEffect([BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, float angle, int length, bool bulldozing)

###### private void FindClosestZone([BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info, ushort block, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) refPos, ref float minD, ref float min2, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) minPos, ref float minAngle)

###### private static bool IsImportantBuilding([BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info, ushort id)

###### private static bool IsImportantBuilding([BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) building)

###### public static bool CheckCollidingBuildings(ulong[] buildingMask, ulong[] segmentMask)

###### private static bool CheckParentNode(ushort building, ulong[] buildingMask, ulong[] segmentMask)

###### public static void ReleaseNonImportantBuildings(ulong[] buildingMask)

###### private [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) CheckSpace([BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info, int relocating, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, float minY, float maxY, float angle, int width, int length, bool test, ulong[] collidingSegmentBuffer, ulong[] collidingBuildingBuffer)

###### public static void IgnoreRelocateSegments(ushort relocateID, ulong[] collidingSegmentBuffer, ulong[] collidingBuildingBuffer)

###### public void SimulationStep()

###### public [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) GetErrors()

###### private void GetPrefabInfo(out [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info, out int relocating)

