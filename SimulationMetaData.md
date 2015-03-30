# [SimulationMetaData](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationMetaData)
**Implements**: [ColossalFramework.IO.IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)  

## Fields
###### public bool m_SystemMap

###### public bool m_BuiltinAsset

###### public [ColossalFramework.Steamworks.PublishedFileId](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Steamworks.PublishedFileId) m_WorkshopPublishedFileId

###### public string m_gameInstanceIdentifier

###### public string m_environment

###### public [SimulationMetaData.MetaBool](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationMetaData.MetaBool) m_invertTraffic

###### public [SimulationMetaData.MetaBool](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationMetaData.MetaBool) m_disableAchievements

###### public System.DateTime m_currentDateTime

###### public string m_MapName

###### public string m_CityName

###### public uint m_newMapAppVersion

###### public uint m_newGameAppVersion

###### public uint m_saveAppVersion

###### public uint m_dataFormatVersion

###### public [SimulationManager.UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) m_updateMode

## Methods
###### public void Merge([SimulationMetaData](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationMetaData) source)

###### public void Serialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public void Deserialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public void AfterDeserialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

