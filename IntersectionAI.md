# public class [IntersectionAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/IntersectionAI)
**Base Class**: [BuildingAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingAI)  

## Fields
###### private int m_cachedConstructionCost

###### private int m_cachedMaintenanceCost

###### private [MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) m_cachedUnlockMilestone

## Methods
###### public void InitializePrefab()

###### protected void GetConstructionCost(bool relocating, out int baseCost, out bool includePaths)

###### public bool CheckUnlocking()

###### private void EnsureCosts()

###### public int GetConstructionCost()

###### public int GetMaintenanceCost()

###### public void GetWidthRange(out int minWidth, out int maxWidth)

###### public void GetLengthRange(out int minLength, out int maxLength)

###### public void GetDecorationArea(out int width, out int length, out float offset)

###### public [MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) GetUnlockMilestone()

###### public bool WorksAsBuilding()

###### public bool WorksAsNet()

