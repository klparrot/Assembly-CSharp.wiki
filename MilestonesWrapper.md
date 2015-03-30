# [MilestonesWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestonesWrapper)
**Implements**: [ICities.IMilestones](https://github.com/cities-skylines/ICities/wiki/ICities.IMilestones)  

## Fields
###### private [UnlockManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/UnlockManager) m_unlockManager

###### private System.Collections.Generic.List<[ICities.IMilestonesExtension](https://github.com/cities-skylines/ICities/wiki/ICities.IMilestonesExtension)> m_MilestonesExtensions

## Properties
###### public [ICities.IManagers](https://github.com/cities-skylines/ICities/wiki/ICities.IManagers) managers { get; }

## Methods
###### private void GetImplementations()

###### public void Release()

###### private void OnMilestonesExtensionsCreated()

###### private void OnMilestonesExtensionsReleased()

###### public void OnRefreshMilestones()

###### public int OnGetPopulationTarget(int originalTarget, int scaledTarget)

###### public string[] EnumerateMilestones()

###### public void UnlockMilestone(string name)

