# [DebugOutputPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/DebugOutputPanel)
**Base Class**: [ColossalFramework.UI.UICustomControl](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UICustomControl)  

## Fields
###### private [ColossalFramework.SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_DebugOuput

###### private [ColossalFramework.UI.UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_Container

###### private bool isShuttingDown

###### private static string kDebugEntryTemplate

###### private static System.Collections.Generic.List<[DebugOutputPanel.Message](https://github.com/cities-skylines/Assembly-CSharp/wiki/DebugOutputPanel.Message)> sPendingMessages

## Methods
###### private void OnApplicationQuit()

###### private void Awake()

###### private void OnEnable()

###### private void OnDisable()

###### private void OnResizePanel([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) c, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) s)

###### private void Update()

###### private void SyncMessages()

###### public static void Show()

###### public static void Hide()

###### public static void AddMessage([ColossalFramework.Plugins.PluginManager.MessageType](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Plugins.PluginManager.MessageType) type, string message)

###### private static void AddMessage([ColossalFramework.Plugins.PluginManager.MessageType](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Plugins.PluginManager.MessageType) type, string message, bool syncing)

###### private void AddMessageInternal([ColossalFramework.Plugins.PluginManager.MessageType](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Plugins.PluginManager.MessageType) type, string message)

###### public void OnClear()

###### public void OnClose()

