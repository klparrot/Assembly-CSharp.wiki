# [BrushOptionPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/BrushOptionPanel)
**Base Class**: [ToolsModifierControl](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolsModifierControl)  

## Fields
###### private [ColossalFramework.SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_IncreaseBrushSize

###### private [ColossalFramework.SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_DecreaseBrushSize

###### private [ColossalFramework.SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_IncreaseBrushStrength

###### private [ColossalFramework.SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_DecreaseBrushStrength

###### public [UnityEngine.Texture2D[]](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_BuiltinBrushes

###### private [ColossalFramework.UI.UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_BrushesContainer

###### private [ColossalFramework.UI.UISlider](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISlider) m_BrushSizeSlider

###### private [ColossalFramework.UI.UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_BrushSizeTextfield

###### private [ColossalFramework.UI.UISlider](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISlider) m_BrushStrengthSlider

###### private [ColossalFramework.UI.UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_BrushStrengthTextfield

###### private ColossalFramework.IO.FileSystemReporter[] m_FileSystemReporter

###### protected int m_SelectedIndex

###### private [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_ScrollPosition

###### public static int sBrushPreviewSize

###### private static float kBrushSizeInterval

###### private static float kBrushStrengthInterval

###### public static string m_BrushesPath

###### private static string[] m_Extensions

###### private const float SLIDER_POWER = 2

## Properties
###### public int selectedIndex { get; set; }

###### public static string brushesPath { get; }

## Methods
###### public void OpenFolder()

###### private void SelectByIndex(int value)

###### private void ProcessKeyEvent([UnityEngine.EventType](http://docs.unity3d.com/ScriptReference/EventType.html) eventType, [UnityEngine.KeyCode](http://docs.unity3d.com/ScriptReference/KeyCode.html) keyCode, [UnityEngine.EventModifiers](http://docs.unity3d.com/ScriptReference/EventModifiers.html) modifiers)

###### private void Update()

###### public void Show()

###### public void Hide()

###### private void SetBrushSize(float val)

###### private void SetBrushStrength(float val)

###### private void Start()

###### private static float GetSliderValue([ColossalFramework.UI.UISlider](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISlider) slider)

###### private static void SetSliderValue([ColossalFramework.UI.UISlider](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISlider) slider, float value)

###### private bool SupportsSingle()

###### private void Awake()

###### private void OnDestroy()

###### private void Refresh(object sender, [ColossalFramework.IO.ReporterEventArgs](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.ReporterEventArgs) e)

###### private void OnVisibilityChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### public void ClearBrushes()

###### public bool AlreadyContains(System.Collections.Generic.List<[UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html)> list, [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) item)

###### private void GetSortData(string str, out string name, out int number)

###### private int BrushesSort([UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) a, [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) b)

###### private void Refresh()

###### protected int GetByIndex([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp)

###### public void OnClick([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void <Awake>m__EC([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) sender, float value)

###### private void <Awake>m__ED([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) sender, string s)

###### private void <Awake>m__EE([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) sender, string s)

###### private void <Awake>m__EF([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) sender, float value)

###### private void <Awake>m__F0([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) sender, string s)

###### private void <Awake>m__F1([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) sender, string s)

###### private void <Refresh>m__F2()

