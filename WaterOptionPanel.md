# public class [WaterOptionPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/WaterOptionPanel)
**Base Class**: [ToolsModifierControl](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolsModifierControl)  

## Fields
###### private [SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_IncreaseCapacity

###### private [SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_DecreaseCapacity

###### private [UISlider](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISlider) m_CapacitySlider

###### private [UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_CapacityTextfield

###### private static float kCapacityInterval

## Constructors
###### static WaterOptionPanel()

## Methods
###### public void Show()

###### public void Hide()

###### private void OnVisibilityChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### private void ProcessKeyEvent([EventType](http://docs.unity3d.com/ScriptReference/EventType.html) eventType, [KeyCode](http://docs.unity3d.com/ScriptReference/KeyCode.html) keyCode, [EventModifiers](http://docs.unity3d.com/ScriptReference/EventModifiers.html) modifiers)

###### private void SetCapacity(float capacity)

###### private void Awake()

