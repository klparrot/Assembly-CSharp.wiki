# public class [ResourceTool](https://github.com/cities-skylines/Assembly-CSharp/wiki/ResourceTool)
**Base Class**: [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase)  

## Fields
###### public [Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/NaturalResourceManager.Resource) m_resource

###### public float m_brushSize

###### public float m_strength

###### public [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_brush

###### public [CursorInfo[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_resourceCursors

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_mousePosition

###### private [Ray](http://docs.unity3d.com/ScriptReference/Ray.html) m_mouseRay

###### private float m_mouseRayLength

###### private bool m_mouseLeftDown

###### private bool m_mouseRightDown

## Methods
###### protected void Awake()

###### protected void OnToolGUI()

###### protected void OnEnable()

###### protected void OnDisable()

###### protected void OnToolUpdate()

###### protected void OnToolLateUpdate()

###### public void SimulationStep()

###### private void ApplyBrush(bool negate)

###### private void ChangeMaterial(ref byte amount, ref byte other, int change)

