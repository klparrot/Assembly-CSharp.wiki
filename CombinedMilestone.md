# public class [CombinedMilestone](https://github.com/cities-skylines/Assembly-CSharp/wiki/CombinedMilestone)
**Base Class**: [MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo)  

## Fields
###### public [MilestoneInfo[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) m_requirePassed

###### public [MilestoneInfo[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) m_forbidPassed

###### public int m_maxPassedCount

###### public int m_requirePassedLimit

###### public int m_forbidPassedLimit

###### public int m_delayWeeks

###### public string m_customPassedID

###### private uint m_startFrame

## Methods
###### public void GetLocalizedProgressImpl(int targetCount, ref [ProgressInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.ProgressInfo) totalProgress, [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[ProgressInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.ProgressInfo)\> subProgress)

###### private void GetPassedProgressInfo(ref [ProgressInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.ProgressInfo) info)

###### private void GetCustomProgressInfo(ref [ProgressInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.ProgressInfo) info)

###### private void GetTimeProgressInfo(ref [ProgressInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.ProgressInfo) info)

###### public int GetComparisonValue()

###### public [Data](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.Data) GetData()

###### public void SetData([Data](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.Data) data)

###### public [Data](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.Data) CheckPassed(bool forceUnlock, bool forceRelock)

###### public void ResetImpl(int maxPassCount, bool directReference, bool onlyUnwritten)

###### public float GetProgress()

