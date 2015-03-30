# public class [LevelUpWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/LevelUpWrapper)
**Implements**: [ILevelUp](https://github.com/cities-skylines/ICities/wiki/ICities.ILevelUp)  

## Fields
###### private List\<[ILevelUpExtension](https://github.com/cities-skylines/ICities/wiki/ICities.ILevelUpExtension)\> m_LevelUpExtensions

## Properties
###### public [IManagers](https://github.com/cities-skylines/ICities/wiki/ICities.IManagers) managers { get; }

## Constructors
###### public LevelUpWrapper([BuildingManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingManager) buildingManager)

## Methods
###### private void GetImplementations()

###### public void Release()

###### private void OnLevelUpExtensionsCreated()

###### private void OnLevelUpExtensionsReleased()

###### public void OnCalculateResidentialLevelUp(ref [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) targetLevel, ref int educationProgress, ref int landValueProgress, ref bool landValueTooLow, int averageEducation, int landValue, ushort buildingID, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) currentLevel)

###### public void OnCalculateCommercialLevelUp(ref [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) targetLevel, ref int wealthProgress, ref int landValueProgress, ref bool landValueTooLow, int averageWealth, int landValue, ushort buildingID, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) currentLevel)

###### public void OnCalculateIndustrialLevelUp(ref [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) targetLevel, ref int educationProgress, ref int serviceProgress, ref bool tooFewServices, int averageEducation, int serviceScore, ushort buildingID, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) currentLevel)

###### public void OnCalculateOfficeLevelUp(ref [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) targetLevel, ref int educationProgress, ref int serviceProgress, ref bool tooFewServices, int averageEducation, int serviceScore, ushort buildingID, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) currentLevel)

