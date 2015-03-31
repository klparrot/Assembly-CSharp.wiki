# public class [TaxMilestone](https://github.com/cities-skylines/Assembly-CSharp/wiki/TaxMilestone)
**Base Class**: [MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo)  

## Fields
###### public bool m_residential

###### public bool m_commercial

###### public bool m_industrial

###### public bool m_office

###### public bool m_subtractResidential

###### public bool m_subtractCommercial

###### public bool m_subtractIndustrial

###### public bool m_subtractOffice

###### public int m_minTaxes

###### public int m_maxTaxes

## Methods
###### public void GetLocalizedProgressImpl(int targetCount, ref [ProgressInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.ProgressInfo) totalProgress, [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[ProgressInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.ProgressInfo)\> subProgress)

###### private void GetProgressInfo(ref [ProgressInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.ProgressInfo) info)

###### public [Data](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.Data) CheckPassed(bool forceUnlock, bool forceRelock)

###### private void CheckRate([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, ref int minTaxes, ref int maxTaxes)

###### private bool CheckRate([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, int minTaxes, int maxTaxes)

###### public float GetProgress()

