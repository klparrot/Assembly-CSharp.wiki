# public class [SeaHeightOptionPanel](https://github.com/klparrot/Assembly-CSharp/wiki/SeaHeightOptionPanel)
**Base Class**: [ToolsModifierControl](https://github.com/klparrot/Assembly-CSharp/wiki/ToolsModifierControl)  

## Fields
###### private [SavedInputKey](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_RaiseSeaHeight

###### private [SavedInputKey](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_LowerSeaHeight

###### private [UISlider](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.UI.UISlider) m_HeightSlider

###### private [UITextField](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_HeightTextfield

###### private static float kSeaHeightInterval

## Constructors
###### static SeaHeightOptionPanel()

## Methods
###### public void Show()

###### public void Hide()

###### private void OnVisibilityChanged([UIComponent](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### private void ProcessKeyEvent([EventType](http://docs.unity3d.com/ScriptReference/EventType.html) eventType, [KeyCode](http://docs.unity3d.com/ScriptReference/KeyCode.html) keyCode, [EventModifiers](http://docs.unity3d.com/ScriptReference/EventModifiers.html) modifiers)

###### private void SetHeight(float height)

###### private void Update()

###### private void Awake()

