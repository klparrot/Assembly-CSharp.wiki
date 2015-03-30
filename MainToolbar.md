# [MainToolbar](https://github.com/cities-skylines/Assembly-CSharp/wiki/MainToolbar)
**Base Class**: [GeneratedPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/GeneratedPanel)  

## Fields
###### private int m_ObjectIndex

###### public [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_OptionsBar

###### public [ColossalFramework.UI.UITextureAtlas](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureAtlas) m_DefaultInfoTooltipAtlas

###### private [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_Bar

###### private [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_FullscreenContainer

###### protected [ColossalFramework.UI.UIMultiStateButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMultiStateButton) m_BulldozerButton

###### private [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase) m_LastTool

###### private [InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) m_LastInfoMode

###### private [InfoManager.SubInfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.SubInfoMode) m_LastSubInfoMode

###### private static string kEmptyContainer

###### private static string kMainToolbarSeparatorTemplate

###### private static string kMainToolbarButtonTemplate

###### private static string kScrollablePanelTemplate

###### private static string kScrollableSubPanelTemplate

###### private static ColossalFramework.UI.PropertyChangedEventHandler<int> <>f__am$cacheE

## Methods
###### protected void Awake()

###### protected void OnDestroy()

###### private void LevelLoaded([SimulationManager.UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) updateMode)

###### public void ResetLastTool()

###### private void OnBulldozerClicked([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnBulldozerStateChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int index)

###### private void UpdateBulldozerButton()

###### private void Update()

###### public void CleanPanel()

###### protected void ResetPanel()

###### private string GetBackgroundIconGroup(string name)

###### private string GetBackgroundSprite([ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) button, string spriteBase, string name, string state)

###### protected [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) SpawnButtonEntry([ColossalFramework.UI.UITabstrip](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITabstrip) strip, string name, string localeID, string spriteBase, bool enabled)

###### protected [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) SpawnButtonEntry([ColossalFramework.UI.UITabstrip](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITabstrip) strip, string name, string localeID, string unlockText, string spriteBase, bool enabled)

###### protected [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) SpawnSubEntry([ColossalFramework.UI.UITabstrip](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITabstrip) strip, string name, string localeID, string unlockText, string spriteBase, bool enabled)

###### protected [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) SpawnButtonEntry([ColossalFramework.UI.UITabstrip](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITabstrip) strip, string name, string localeID, string unlockText, string spriteBase, bool enabled, bool forceFillContainer)

###### protected [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) SpawnSeparator([ColossalFramework.UI.UITabstrip](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITabstrip) strip)

###### protected [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) SpawnSmallSeparator([ColossalFramework.UI.UITabstrip](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITabstrip) strip)

###### private void ProfiledRefreshPanel()

###### public void RefreshPanel()

###### protected void OnEnable()

###### protected void OnDisable()

###### public void ShowPoliciesPanel(byte district)

###### public void ShowEconomyPanel(int tabIndex)

###### private static void <Awake>m__1F([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) p, int i)

###### private void <OnBulldozerStateChanged>m__20(float val)

###### private void <OnBulldozerStateChanged>m__21(float val)

###### private void <OnBulldozerStateChanged>m__22()

