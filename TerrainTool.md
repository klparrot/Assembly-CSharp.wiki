# public class [TerrainTool](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainTool)
**Base Class**: [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase)  

## Fields
###### public [Mode](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainTool.Mode) m_mode

###### public float m_brushSize

###### public float m_strength

###### public [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_brush

###### public [CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_shiftCursor

###### public [CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_levelCursor

###### public [CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_softenCursor

###### public [CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_slopeCursor

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_mousePosition

###### [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_startPosition

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_endPosition

###### private [Ray](http://docs.unity3d.com/ScriptReference/Ray.html) m_mouseRay

###### private float m_mouseRayLength

###### private bool m_mouseLeftDown

###### private bool m_mouseRightDown

###### private bool m_mouseRayValid

###### private bool m_strokeEnded

###### private int m_strokeXmin

###### private int m_strokeXmax

###### private int m_strokeZmin

###### private int m_strokeZmax

###### private int m_undoBufferFreePointer

###### private List\<[UndoStroke](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainTool.UndoStroke)\> m_undoList

###### private bool m_strokeInProgress

###### private bool m_undoRequest

###### private [SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_UndoKey

## Methods
###### public bool IsUndoAvailable()

###### public void Undo()

###### public void ResetUndoBuffer()

###### protected void Awake()

###### protected void OnToolGUI()

###### protected void OnEnable()

###### private void OnLevelLoaded([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### protected void OnDisable()

###### protected void OnDestroy()

###### protected void OnToolUpdate()

###### protected void OnToolLateUpdate()

###### public void SimulationStep()

###### private int GetFreeUndoSpace()

###### private void EndStroke()

###### public void ApplyUndo()

###### private void ApplyBrush()

