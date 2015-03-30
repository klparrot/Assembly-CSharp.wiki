# [TaxMilestone](https://github.com/cities-skylines/Assembly-CSharp/wiki/TaxMilestone)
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
###### public void GetLocalizedProgressImpl(int targetCount, ref [MilestoneInfo.ProgressInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.ProgressInfo) totalProgress, FastList<[MilestoneInfo.ProgressInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.ProgressInfo)> subProgress)

###### private void GetProgressInfo(ref [MilestoneInfo.ProgressInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.ProgressInfo) info)

###### public [MilestoneInfo.Data](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo.Data) CheckPassed(bool forceUnlock, bool forceRelock)

###### private void CheckRate([ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, ref int minTaxes, ref int maxTaxes)

###### private bool CheckRate([ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, int minTaxes, int maxTaxes)

###### public float GetProgress()

