# public class [DebugOutputPanel](https://github.com/klparrot/Assembly-CSharp/wiki/DebugOutputPanel)
**Base Class**: [UICustomControl](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.UI.UICustomControl)  

## Fields
###### private [SavedInputKey](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_DebugOuput

###### private [UIScrollablePanel](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_Container

###### private bool isShuttingDown

###### private static string kDebugEntryTemplate

###### private static List\<[Message](https://github.com/klparrot/Assembly-CSharp/wiki/DebugOutputPanel.Message)\> sPendingMessages

## Constructors
###### static DebugOutputPanel()

## Methods
###### private void OnApplicationQuit()

###### private void Awake()

###### private void OnEnable()

###### private void OnDisable()

###### private void OnResizePanel([UIComponent](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) c, [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) s)

###### private void Update()

###### private void SyncMessages()

###### public static void Show()

###### public static void Hide()

###### public static void AddMessage([MessageType](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.Plugins.PluginManager.MessageType) type, string message)

###### private static void AddMessage([MessageType](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.Plugins.PluginManager.MessageType) type, string message, bool syncing)

###### private void AddMessageInternal([MessageType](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.Plugins.PluginManager.MessageType) type, string message)

###### public void OnClear()

###### public void OnClose()

