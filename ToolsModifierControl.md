# public abstract class [ToolsModifierControl](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolsModifierControl)
**Base Class**: [UICustomControl](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UICustomControl)  

## Fields
###### private [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_CloseToolbarButton

###### private static [CameraController](https://github.com/cities-skylines/Assembly-CSharp/wiki/CameraController) m_CameraController

###### private static [UnlockingPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/UnlockingPanel) m_UnlockingPanel

###### private static [TutorialAdvisorPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/TutorialAdvisorPanel) m_AdvisorPanel

###### private static [EconomyPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyPanel) m_EconomyPanel

###### private static [PoliciesPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/PoliciesPanel) m_PoliciesPanel

###### private static [InfoViewsPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoViewsPanel) m_InfoViewsPanel

###### private static [MainToolbar](https://github.com/cities-skylines/Assembly-CSharp/wiki/MainToolbar) m_MainToolbar

###### private static [UIMultiStateButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMultiStateButton) m_BulldozerButton

###### private static [ToolController](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolController) m_ToolController

###### private static Dictionary\<Type, [ToolBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase)\> m_Tools

###### private static string[] sHappinessLevels

## Properties
###### public [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) closeToolbarButton { get; }

###### public static [MainToolbar](https://github.com/cities-skylines/Assembly-CSharp/wiki/MainToolbar) mainToolbar { get; }

###### public static [UIMultiStateButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMultiStateButton) bulldozerButton { get; }

###### public static [ToolController](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolController) toolController { get; }

###### public bool isMapEditor { get; }

###### public bool isAssetEditor { get; }

###### public bool isGame { get; }

###### public static [EconomyPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyPanel) economyPanel { get; }

###### public static [CameraController](https://github.com/cities-skylines/Assembly-CSharp/wiki/CameraController) cameraController { get; }

###### public static [UnlockingPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/UnlockingPanel) unlockingPanel { get; }

###### public static [TutorialAdvisorPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/TutorialAdvisorPanel) advisorPanel { get; }

###### public static [PoliciesPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/PoliciesPanel) policiesPanel { get; }

###### public static [InfoViewsPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoViewsPanel) infoViewsPanel { get; }

###### public static bool keepThisWorldInfoPanel { get; set; }

## Constructors
###### static ToolsModifierControl()

## Methods
###### internal static string GetHappinessString([Happiness](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Happiness) happinessLevel)

###### public void CloseEverything()

###### public void CloseAllPanels()

###### public void CloseToolbar()

###### private static void CollectTools()

###### public static T SetTool()

###### public static T GetTool()

###### public static T GetCurrentTool()

###### private void OnDestroy()

###### public static bool IsUnlocked([MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) milestone)

###### public static bool IsUnlocked([Types](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Types) policyType)

###### public static bool IsUnlocked([Policies](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Policies) policy)

###### public static bool GetUnlockingInfo([MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) milestone, out string unlockDesc, out string currentValue, out string targetValue, out string progress, out string locked)

###### public static bool IsUnlocked([Feature](https://github.com/cities-skylines/Assembly-CSharp/wiki/UnlockManager.Feature) feature)

###### public static bool IsUnlocked([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service)

###### public static bool IsUnlocked([Zone](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Zone) zone)

###### public static bool IsUnlocked([SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService)

###### public static bool IsUnlocked([InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) mode)

