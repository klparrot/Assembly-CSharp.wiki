# public class [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase)
**Base Class**: [MonoBehaviour](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html)  

## Fields
###### protected [ToolController](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolController) m_toolController

###### private [InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) m_forcedInfoMode

###### private static string kCursorInfoErrorColor

###### private static string kCursorInfoNormalColor

###### private static string kCursorInfoCloseColorTag

###### private static [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_CursorInfoLabel

###### private static [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_FullscreenContainer

## Properties
###### public static [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) cursorInfoLabel { get; }

###### public static [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) fullscreenContainer { get; }

###### protected [CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) ToolCursor { get; set; }

## Constructors
###### static ToolBase()

## Methods
###### protected void OnGUI()

###### protected void Update()

###### protected void LateUpdate()

###### protected void OnToolGUI()

###### protected void OnToolUpdate()

###### protected void OnToolLateUpdate()

###### protected void ForceInfoMode([InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) mode, [SubInfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.SubInfoMode) subMode)

###### protected [Color](http://docs.unity3d.com/ScriptReference/Color.html) GetToolColor(bool warning, bool error)

###### protected void Awake()

###### protected void OnDestroy()

###### protected void OnEnable()

###### protected void OnDisable()

###### public void RenderGeometry([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void RenderOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void PlayAudio([ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo)

###### protected void ShowToolInfo(bool show, string text, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos)

###### public void SimulationStep()

###### public [ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) GetErrors()

###### protected static bool RayCast([RaycastInput](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.RaycastInput) input, out [RaycastOutput](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.RaycastOutput) output)

