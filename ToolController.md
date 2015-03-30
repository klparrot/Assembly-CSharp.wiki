# public class [ToolController](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolController)
**Base Class**: [MonoBehaviour](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html)  

## Fields
###### public [Availability](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Availability) m_mode

###### public [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) m_editPrefabInfo

###### public [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_brushMaterial

###### public [Texture2D[]](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_brushes

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) m_validColor

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) m_warningColor

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) m_errorColor

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) m_validColorInfo

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) m_warningColorInfo

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) m_errorColorInfo

###### public bool m_enableDevUI

###### public [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) m_prevPrefabInfo

###### public [Vector3[]](http://docs.unity3d.com/ScriptReference/Vector3.html) m_prefabVertices

###### public int[] m_prefabTriangles

###### public [DeveloperUI](https://github.com/cities-skylines/Assembly-CSharp/wiki/DeveloperUI) m_developerUI

###### private [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase) m_currentTool

###### private [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase) m_nextTool

###### private [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_brush

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_brushPosition

###### private float m_brushSize

###### private float[] m_brushData

###### private [ToolBase[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase) m_tools

###### private [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_brushMaterial2

###### private int ID_BrushTex

###### private int ID_BrushWS

###### private bool m_isInsideUI

###### private bool m_hasInputFocus

###### private ulong[] m_collidingSegments1

###### private ulong[] m_collidingSegments2

###### private ulong[] m_collidingBuildings1

###### private ulong[] m_collidingBuildings2

###### private int m_collidingDepth

###### private [CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_toolCursor

###### private [CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_wasToolCursor

###### private [EditPrefabChanged](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolController.EditPrefabChanged) eventEditPrefabChanged

## Properties
###### public [ToolBase[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase) Tools { get; }

###### public [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase) CurrentTool { get; set; }

###### public [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase) NextTool { get; }

###### public bool IsInsideUI { get; }

###### public bool HasInputFocus { get; }

###### public [CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) ToolCursor { get; set; }

###### public float[] BrushData { get; }

## Methods
###### private void Awake()

###### private void OnDestroy()

###### private void Update()

###### private void LateUpdate()

###### public void SetBrush([Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) brush, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) brushPosition, float brushSize)

###### public void RenderBrush([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### private void SetTool([ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase) tool)

###### public void RenderCollidingNotifications([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ushort ignoreSegment, ushort ignoreBuilding)

###### public void RenderColliding([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [Color](http://docs.unity3d.com/ScriptReference/Color.html) importantSegmentColor, [Color](http://docs.unity3d.com/ScriptReference/Color.html) nonImportantSegmentColor, [Color](http://docs.unity3d.com/ScriptReference/Color.html) importantBuildingColor, [Color](http://docs.unity3d.com/ScriptReference/Color.html) nonImportantBuildingColor, ushort ignoreSegment, ushort ignoreBuilding)

###### public void ReadPrefabMesh()

###### public IEnumerator RemoveDecorations()

###### public IEnumerator LoadDecorations()

###### public IEnumerator SaveDecorations()

###### public void BeginColliding(out ulong[] collidingSegments, out ulong[] collidingBuildings)

###### public void ResetColliding()

###### public void EndColliding()

###### public void ClearColliding()

###### public bool RaycastEditObject([Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) ray, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) hitPos)

