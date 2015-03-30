# [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase)
**Base Class**: [UnityEngine.MonoBehaviour](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html)  

## Fields
###### protected [ToolController](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolController) m_toolController

###### private [InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) m_forcedInfoMode

###### private static string kCursorInfoErrorColor

###### private static string kCursorInfoNormalColor

###### private static string kCursorInfoCloseColorTag

###### private static [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_CursorInfoLabel

###### private static [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_FullscreenContainer

## Properties
###### public static [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) cursorInfoLabel { get; }

###### public static [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) fullscreenContainer { get; }

###### protected [ColossalFramework.CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) ToolCursor { get; set; }

## Methods
###### protected void OnGUI()

###### protected void Update()

###### protected void LateUpdate()

###### protected void OnToolGUI()

###### protected void OnToolUpdate()

###### protected void OnToolLateUpdate()

###### protected void ForceInfoMode([InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) mode, [InfoManager.SubInfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.SubInfoMode) subMode)

###### protected [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) GetToolColor(bool warning, bool error)

###### protected void Awake()

###### protected void OnDestroy()

###### protected void OnEnable()

###### protected void OnDisable()

###### public void RenderGeometry([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void RenderOverlay([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void PlayAudio([AudioManager.ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo)

###### protected void ShowToolInfo(bool show, string text, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos)

###### public void SimulationStep()

###### public [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) GetErrors()

###### protected static bool RayCast([ToolBase.RaycastInput](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.RaycastInput) input, out [ToolBase.RaycastOutput](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.RaycastOutput) output)

