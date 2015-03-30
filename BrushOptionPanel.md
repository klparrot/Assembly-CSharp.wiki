# public class [BrushOptionPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/BrushOptionPanel)
**Base Class**: [ToolsModifierControl](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolsModifierControl)  

## Fields
###### private [SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_IncreaseBrushSize

###### private [SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_DecreaseBrushSize

###### private [SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_IncreaseBrushStrength

###### private [SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_DecreaseBrushStrength

###### public [Texture2D[]](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_BuiltinBrushes

###### private [UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_BrushesContainer

###### private [UISlider](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISlider) m_BrushSizeSlider

###### private [UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_BrushSizeTextfield

###### private [UISlider](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISlider) m_BrushStrengthSlider

###### private [UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_BrushStrengthTextfield

###### private [FileSystemReporter[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.FileSystemReporter) m_FileSystemReporter

###### protected int m_SelectedIndex

###### private [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_ScrollPosition

###### public static int sBrushPreviewSize

###### private static float kBrushSizeInterval

###### private static float kBrushStrengthInterval

###### public static string m_BrushesPath

###### private static string[] m_Extensions

###### private const float SLIDER_POWER = 2

## Properties
###### public int selectedIndex { get; set; }

###### public static string brushesPath { get; }

## Constructors
###### static BrushOptionPanel()

## Methods
###### public void OpenFolder()

###### private void SelectByIndex(int value)

###### private void ProcessKeyEvent([EventType](http://docs.unity3d.com/ScriptReference/EventType.html) eventType, [KeyCode](http://docs.unity3d.com/ScriptReference/KeyCode.html) keyCode, [EventModifiers](http://docs.unity3d.com/ScriptReference/EventModifiers.html) modifiers)

###### private void Update()

###### public void Show()

###### public void Hide()

###### private void SetBrushSize(float val)

###### private void SetBrushStrength(float val)

###### private void Start()

###### private static float GetSliderValue([UISlider](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISlider) slider)

###### private static void SetSliderValue([UISlider](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISlider) slider, float value)

###### private bool SupportsSingle()

###### private void Awake()

###### private void OnDestroy()

###### private void Refresh(object sender, [ReporterEventArgs](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.ReporterEventArgs) e)

###### private void OnVisibilityChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### public void ClearBrushes()

###### public bool AlreadyContains(List\<[Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html)\> list, [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) item)

###### private void GetSortData(string str, out string name, out int number)

###### private int BrushesSort([Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) a, [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) b)

###### private void Refresh()

###### protected int GetByIndex([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp)

###### public void OnClick([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

