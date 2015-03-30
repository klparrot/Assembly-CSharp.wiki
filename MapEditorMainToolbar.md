# [MapEditorMainToolbar](https://github.com/cities-skylines/Assembly-CSharp/wiki/MapEditorMainToolbar)
**Base Class**: [MainToolbar](https://github.com/cities-skylines/Assembly-CSharp/wiki/MainToolbar)  

## Fields
###### private int m_ImportHeightmapsIndex

###### private int m_ExportHeightmapsIndex

###### private [ImportHeightmapPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImportHeightmapPanel) m_ImportHeightmapsPanel

###### private [ExportHeightmapPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/ExportHeightmapPanel) m_ExportHeightmapsPanel

###### private static ColossalFramework.PositionData`1[ItemClass.Service][] kServices

## Properties
###### public [ImportHeightmapPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImportHeightmapPanel) importHeightmapsPanel { get; }

###### public [ExportHeightmapPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/ExportHeightmapPanel) exportHeightmapsPanel { get; }

## Methods
###### protected void OnEnable()

###### protected void OnDisable()

###### public void RefreshPanel()

###### private void ShowHideHeightmapsPanels([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int index)

