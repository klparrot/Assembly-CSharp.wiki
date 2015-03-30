# [BrushOptionPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/BrushOptionPanel)
**Base Class**: [ToolsModifierControl](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolsModifierControl)  

## Fields
###### private [SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_IncreaseBrushSize

###### private [SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_DecreaseBrushSize

###### private [SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_IncreaseBrushStrength

###### private [SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_DecreaseBrushStrength

###### public Texture2D[] m_BuiltinBrushes

###### private [UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_BrushesContainer

###### private [UISlider](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISlider) m_BrushSizeSlider

###### private [UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_BrushSizeTextfield

###### private [UISlider](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISlider) m_BrushStrengthSlider

###### private [UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_BrushStrengthTextfield

###### private FileSystemReporter[] m_FileSystemReporter

###### protected int m_SelectedIndex

###### private Vector2 m_ScrollPosition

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

###### private void ProcessKeyEvent(EventType eventType, KeyCode keyCode, EventModifiers modifiers)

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

###### public bool AlreadyContains(List\<Texture2D\> list, Texture2D item)

###### private void GetSortData(string str, out string name, out int number)

###### private int BrushesSort(Texture2D a, Texture2D b)

###### private void Refresh()

###### protected int GetByIndex([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp)

###### public void OnClick([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void <Awake>m__EC([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) sender, float value)

###### private void <Awake>m__ED([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) sender, string s)

###### private void <Awake>m__EE([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) sender, string s)

###### private void <Awake>m__EF([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) sender, float value)

###### private void <Awake>m__F0([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) sender, string s)

###### private void <Awake>m__F1([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) sender, string s)

###### private void <Refresh>m__F2()

