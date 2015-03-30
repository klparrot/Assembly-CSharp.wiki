# [ToolController](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolController)
**Base Class**: [UnityEngine.MonoBehaviour](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html)  

## Fields
###### public [ItemClass.Availability](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Availability) m_mode

###### public [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) m_editPrefabInfo

###### public [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_brushMaterial

###### public [UnityEngine.Texture2D[]](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_brushes

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) m_validColor

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) m_warningColor

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) m_errorColor

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) m_validColorInfo

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) m_warningColorInfo

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) m_errorColorInfo

###### public bool m_enableDevUI

###### public [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) m_prevPrefabInfo

###### public [UnityEngine.Vector3[]](http://docs.unity3d.com/ScriptReference/Vector3.html) m_prefabVertices

###### public int[] m_prefabTriangles

###### public [DeveloperUI](https://github.com/cities-skylines/Assembly-CSharp/wiki/DeveloperUI) m_developerUI

###### private [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase) m_currentTool

###### private [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase) m_nextTool

###### private [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_brush

###### private [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_brushPosition

###### private float m_brushSize

###### private float[] m_brushData

###### private ToolBase[] m_tools

###### private [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_brushMaterial2

###### private int ID_BrushTex

###### private int ID_BrushWS

###### private bool m_isInsideUI

###### private bool m_hasInputFocus

###### private ulong[] m_collidingSegments1

###### private ulong[] m_collidingSegments2

###### private ulong[] m_collidingBuildings1

###### private ulong[] m_collidingBuildings2

###### private int m_collidingDepth

###### private [ColossalFramework.CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_toolCursor

###### private [ColossalFramework.CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_wasToolCursor

###### private [ToolController.EditPrefabChanged](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolController.EditPrefabChanged) eventEditPrefabChanged

## Properties
###### public ToolBase[] Tools { get; }

###### public [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase) CurrentTool { get; set; }

###### public [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase) NextTool { get; }

###### public bool IsInsideUI { get; }

###### public bool HasInputFocus { get; }

###### public [ColossalFramework.CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) ToolCursor { get; set; }

###### public float[] BrushData { get; }

## Methods
###### public void add_eventEditPrefabChanged([ToolController.EditPrefabChanged](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolController.EditPrefabChanged) value)

###### public void remove_eventEditPrefabChanged([ToolController.EditPrefabChanged](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolController.EditPrefabChanged) value)

###### private void Awake()

###### private void OnDestroy()

###### private void Update()

###### private void LateUpdate()

###### public void SetBrush([UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) brush, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) brushPosition, float brushSize)

###### public void RenderBrush([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### private void SetTool([ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase) tool)

###### public void RenderCollidingNotifications([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ushort ignoreSegment, ushort ignoreBuilding)

###### public void RenderColliding([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) importantSegmentColor, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) nonImportantSegmentColor, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) importantBuildingColor, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) nonImportantBuildingColor, ushort ignoreSegment, ushort ignoreBuilding)

###### public void ReadPrefabMesh()

###### public System.Collections.IEnumerator RemoveDecorations()

###### public System.Collections.IEnumerator LoadDecorations()

###### public System.Collections.IEnumerator SaveDecorations()

###### public void BeginColliding(out ulong[] collidingSegments, out ulong[] collidingBuildings)

###### public void ResetColliding()

###### public void EndColliding()

###### public void ClearColliding()

###### public bool RaycastEditObject([ColossalFramework.Math.Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) ray, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) hitPos)

