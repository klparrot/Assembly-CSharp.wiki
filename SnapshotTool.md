# [SnapshotTool](https://github.com/cities-skylines/Assembly-CSharp/wiki/SnapshotTool)
**Base Class**: [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase)  

## Fields
###### private string m_Path

###### public [ColossalFramework.CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_cursor

###### private bool[] m_UICache

###### private float m_LastSnapshotTime

###### public const int kSteamWidth = 644

###### public const int kSteamHeight = 360

## Properties
###### public string snapShotPath { get; }

## Methods
###### protected void Awake()

###### protected void OnToolGUI()

###### private System.Collections.IEnumerator Snapshot(int width, int height)

###### protected void OnEnable()

###### protected void OnDisable()

