# public class [StatisticMilestone](https://github.com/cities-skylines/Assembly-CSharp/wiki/StatisticMilestone)
**Base Class**: [MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo)  

## Fields
###### public [StatisticType](https://github.com/cities-skylines/Assembly-CSharp/wiki/StatisticType) m_value

###### public [StatisticType](https://github.com/cities-skylines/Assembly-CSharp/wiki/StatisticType) m_divider

###### public [StatisticType](https://github.com/cities-skylines/Assembly-CSharp/wiki/StatisticType) m_subtract

###### public int m_arrayIndex

###### public int m_dividerIndex

###### public int m_subtractIndex

###### public int m_resultOffsetInt

###### public int m_targetTotalInt

###### public int m_targetLatestInt

###### public int m_resultOffsetFloat

###### public float m_targetTotalFloat

###### public float m_targetLatestFloat

###### private static string[] m_buildingTypeStrings

## Constructors
###### static StatisticMilestone()

## Methods
###### public void GetLocalizedProgressImpl(int targetCount, ref [ProgressInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.ProgressInfo) totalProgress, [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[ProgressInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.ProgressInfo)\> subProgress)

###### private void GetProgressInfo(ref [ProgressInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.ProgressInfo) info)

###### private void ModifyValueName(ref string name, [StatisticType](https://github.com/cities-skylines/Assembly-CSharp/wiki/StatisticType) type, int arrayIndex)

###### private void ModifyValue(ref long value)

###### private void ModifyValue(ref float value)

###### public [Data](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.Data) CheckPassed(bool forceUnlock, bool forceRelock)

###### public float GetProgress()

