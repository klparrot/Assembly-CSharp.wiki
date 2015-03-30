# public class [BuildingInstanceGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInstanceGuide)
**Base Class**: [GuideTriggerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideTriggerBase)  
**Implements**: [IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)  

## Fields
###### public uint m_buildIndex

###### public ushort m_buildingID

## Methods
###### public void Activate([GuideInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideInfo) guideInfo, ushort buildingID)

###### public void Deactivate(ushort buildingID, bool soft)

###### public void Deactivate()

###### public void Disable()

###### public bool Validate()

###### public void Serialize([DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public void Deserialize([DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public void AfterDeserialize([DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

