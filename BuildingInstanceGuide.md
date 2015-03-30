# [BuildingInstanceGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInstanceGuide)
**Base Class**: [GuideTriggerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideTriggerBase)  
**Implements**: [ColossalFramework.IO.IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)  

## Fields
###### public uint m_buildIndex

###### public ushort m_buildingID

## Methods
###### public void Activate([GuideInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideInfo) guideInfo, ushort buildingID)

###### public void Deactivate(ushort buildingID, bool soft)

###### public void Deactivate()

###### public void Disable()

###### public bool Validate()

###### public void Serialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public void Deserialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public void AfterDeserialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

