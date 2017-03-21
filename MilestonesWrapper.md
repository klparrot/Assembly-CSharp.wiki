# public class [MilestonesWrapper](https://github.com/klparrot/Assembly-CSharp/wiki/MilestonesWrapper)
**Implements**: [IMilestones](https://github.com/klparrot/ICities/wiki/ICities.IMilestones)  

## Fields
###### private [UnlockManager](https://github.com/klparrot/Assembly-CSharp/wiki/UnlockManager) m_unlockManager

###### private List\<[IMilestonesExtension](https://github.com/klparrot/ICities/wiki/ICities.IMilestonesExtension)\> m_MilestonesExtensions

## Properties
###### public [IManagers](https://github.com/klparrot/ICities/wiki/ICities.IManagers) managers { get; }

## Constructors
###### public MilestonesWrapper([UnlockManager](https://github.com/klparrot/Assembly-CSharp/wiki/UnlockManager) unlockManager)

## Methods
###### private void GetImplementations()

###### public void Release()

###### private void OnMilestonesExtensionsCreated()

###### private void OnMilestonesExtensionsReleased()

###### public void OnRefreshMilestones()

###### public int OnGetPopulationTarget(int originalTarget, int scaledTarget)

###### public string[] EnumerateMilestones()

###### public void UnlockMilestone(string name)

