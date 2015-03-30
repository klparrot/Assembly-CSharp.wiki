# [ManualMilestone](https://github.com/cities-skylines/Assembly-CSharp/wiki/ManualMilestone)
**Base Class**: [MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo)  

## Fields
###### public [ManualMilestone.Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/ManualMilestone.Type) m_type

###### public [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) m_prefab

## Methods
###### public void GetLocalizedProgressImpl(int targetCount, ref [MilestoneInfo.ProgressInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.ProgressInfo) totalProgress, FastList<[MilestoneInfo.ProgressInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.ProgressInfo)> subProgress)

###### private void GetProgressInfo(int targetCount, ref [MilestoneInfo.ProgressInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.ProgressInfo) info)

###### public int GetComparisonValue()

###### public void SetData([MilestoneInfo.Data](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.Data) data)

###### public void Unlock()

###### public void Relock()

###### public [MilestoneInfo.Data](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.Data) CheckPassed(bool forceUnlock, bool forceRelock)

###### public int GetPassCount()

###### public float GetProgress()

