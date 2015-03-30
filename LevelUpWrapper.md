# [LevelUpWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/LevelUpWrapper)
**Implements**: [ICities.ILevelUp](https://github.com/cities-skylines/ICities/wiki/ICities.ILevelUp)  

## Fields
###### private System.Collections.Generic.List<[ICities.ILevelUpExtension](https://github.com/cities-skylines/ICities/wiki/ICities.ILevelUpExtension)> m_LevelUpExtensions

## Properties
###### public [ICities.IManagers](https://github.com/cities-skylines/ICities/wiki/ICities.IManagers) managers { get; }

## Methods
###### private void GetImplementations()

###### public void Release()

###### private void OnLevelUpExtensionsCreated()

###### private void OnLevelUpExtensionsReleased()

###### public void OnCalculateResidentialLevelUp(ref [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) targetLevel, ref int educationProgress, ref int landValueProgress, ref bool landValueTooLow, int averageEducation, int landValue, ushort buildingID, [ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) currentLevel)

###### public void OnCalculateCommercialLevelUp(ref [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) targetLevel, ref int wealthProgress, ref int landValueProgress, ref bool landValueTooLow, int averageWealth, int landValue, ushort buildingID, [ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) currentLevel)

###### public void OnCalculateIndustrialLevelUp(ref [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) targetLevel, ref int educationProgress, ref int serviceProgress, ref bool tooFewServices, int averageEducation, int serviceScore, ushort buildingID, [ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) currentLevel)

###### public void OnCalculateOfficeLevelUp(ref [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) targetLevel, ref int educationProgress, ref int serviceProgress, ref bool tooFewServices, int averageEducation, int serviceScore, ushort buildingID, [ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) currentLevel)

