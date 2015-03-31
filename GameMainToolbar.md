# public class [GameMainToolbar](https://github.com/cities-skylines/Assembly-CSharp/wiki/GameMainToolbar)
**Base Class**: [MainToolbar](https://github.com/cities-skylines/Assembly-CSharp/wiki/MainToolbar)  

## Fields
###### private [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_AdvisorFocus

###### protected int m_PoliciesIndex

###### protected int m_EconomyIndex

###### private int m_LastSelection

###### private bool m_EventsRegistered

###### private static [PositionData`1[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.PositionData`1) kServices

## Constructors
###### static GameMainToolbar()

## Methods
###### protected void OnEnable()

###### protected void OnDisable()

###### public void ShowPoliciesPanel(byte district)

###### public void ShowEconomyPanel(int tabIndex)

###### private void ShowHidePoliciesPanel([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### private void ShowHideEconomyPanel([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### private void SetAdvisorFocus([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) component, int idx)

###### public void UpdateAdvisor()

###### private string GetUnlockText([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service)

###### private string GetUnlockText([Feature](https://github.com/cities-skylines/Assembly-CSharp/wiki/UnlockManager.Feature) feature)

###### public void CleanPanel()

###### public void RefreshPanel()

###### public void ShowAdvisor([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### public void ShowUnlockPanel()

