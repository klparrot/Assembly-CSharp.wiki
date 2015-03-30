# public abstract class [InfoViewPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoViewPanel)
**Base Class**: [ToolsModifierControl](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolsModifierControl)  

## Fields
###### private [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_CloseButton

###### protected [UITabstrip](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITabstrip) m_Tabstrip

###### private [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_DesiredPosition

###### private [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_ViewsPanelOffset

## Methods
###### protected void Start()

###### private void OnEnable()

###### private void OnDisable()

###### protected void OnLevelLoaded([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) updateMode)

###### protected void OnVisibilityChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### public void OnCloseButton()

###### protected int GetPercentage(int capacity, int need)

###### protected int GetPercentage(int capacity, int need, int needMin, int needMax)

###### protected void Update()

###### protected void UpdatePanel()

