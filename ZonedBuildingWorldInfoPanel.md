# public sealed class [ZonedBuildingWorldInfoPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/ZonedBuildingWorldInfoPanel)
**Base Class**: [BuildingWorldInfoPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingWorldInfoPanel)  

## Fields
###### public Color m_LevelProgressColor

###### public Color m_LevelCompleteColor

###### public Color m_LevelCompleteColorBlink

###### public Color32 m_ChildColor

###### public Color32 m_TeenColor

###### public Color32 m_YoungColor

###### public Color32 m_AdultColor

###### public Color32 m_SeniorColor

###### public Color32 m_UneducatedColor

###### public Color32 m_EducatedColor

###### public Color32 m_WellEducatedColor

###### public Color32 m_HighlyEducatedColor

###### public Color32 m_UnoccupiedWorkplaceColor

###### public float m_WorkersColorScalar

###### private [UITabContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITabContainer) m_ZoneTypeInfo

###### private [UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_ZoneIcon

###### private [UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_HappinessIcon

###### private [UISprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UISprite) m_LevelSprite

###### private [UIPanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIPanel) m_LevelProgress

###### private [UIProgressBar[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIProgressBar) m_Levels

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_Type

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_Status

###### private [UIRadialChart](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIRadialChart) m_AgeChart

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_ChildLegend

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_TeenLegend

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_YoungLegend

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_AdultLegend

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_SeniorLegend

###### private [UIRadialChart](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIRadialChart) m_EducationChart

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_UneducatedLegend

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_EducatedLegend

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_WellEducatedLegend

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_HighlyEducatedLegend

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_JobsAvailLegend

###### private [UIRadialChart](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIRadialChart) m_WorkPlacesEducationChart

###### private [UIRadialChart](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIRadialChart) m_WorkersEducationChart

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_WorkSituation

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_UneducatedPlaces

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_UneducatedWorkers

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_EducatedPlaces

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_EducatedWorkers

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_WellEducatedPlaces

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_WellEducatedWorkers

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_HighlyEducatedPlaces

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_HighlyEducatedWorkers

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_OverWorkSituation

## Methods
###### protected void OnSetTarget()

###### private Color32 MultiplyColor(Color col, float scalar)

###### protected void Start()

###### public static int GetMaxLevel([Zone](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Zone) zone)

###### public static int GetMaxLevel([ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) klass)

###### private void UpdateLevels([ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) klass, float levelProgress, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) building)

###### private void UpdateWorkers(ushort buildingID, [BuildingAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingAI) ai, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) building)

###### private void UpdateResidential(ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) building)

###### private static int GetValue(int value, int total)

###### private bool IsAbandonned(ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) building)

###### protected void UpdateBindings()

