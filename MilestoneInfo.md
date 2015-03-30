# [MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo)
**Base Class**: [UnityEngine.ScriptableObject](http://docs.unity3d.com/ScriptReference/ScriptableObject.html)  

## Fields
###### public [MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) m_prevMilestone

###### public [MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) m_nextMilestone

###### public int m_rewardCash

###### public [MessageInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageInfo) m_reachMessage

###### public string m_steamAchievementName

###### public bool m_openUnlockPanel

###### public bool m_hidden

###### public bool m_canRelock

###### public bool m_isGlobal

###### public [MilestoneInfo.Data](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.Data) m_data

###### public bool m_written

###### public int m_maxPassCount

###### public bool m_directReference

###### public bool m_checkNeeded

###### private string m_name

###### private static [MilestoneInfo.ProgressInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.ProgressInfo) m_totalProgress

###### private static FastList<[MilestoneInfo.ProgressInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.ProgressInfo)> m_subProgress

## Methods
###### private void OnEnable()

###### public string GetLocalizedName()

###### public [MilestoneInfo.ProgressInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.ProgressInfo) GetLocalizedProgress()

###### public [MilestoneInfo.ProgressInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.ProgressInfo) GetLocalizedProgress(out FastList<[MilestoneInfo.ProgressInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.ProgressInfo)> subProgress)

###### public void GetLocalizedProgressImpl(int targetCount, ref [MilestoneInfo.ProgressInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.ProgressInfo) totalProgress, FastList<[MilestoneInfo.ProgressInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.ProgressInfo)> subProgress)

###### public int GetComparisonValue()

###### public [MilestoneInfo.Data](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.Data) GetData()

###### public void SetData([MilestoneInfo.Data](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.Data) data)

###### public [MilestoneInfo.Data](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.Data) CheckPassed(bool forceUnlock, bool forceRelock)

###### public void Reset(bool onlyUnwritten)

###### public void ResetImpl(int maxPassCount, bool directReference, bool onlyUnwritten)

###### public float GetProgress()

###### public bool IsPassed()

