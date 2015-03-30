# [NetNodeInstanceGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNodeInstanceGuide)
**Base Class**: [GuideTriggerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideTriggerBase)  
**Implements**: [ColossalFramework.IO.IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)  

## Fields
###### public [Notification.Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) m_problems

###### public uint m_buildIndex

###### public ushort m_nodeID

## Methods
###### public void Activate([GuideInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideInfo) guideInfo, ushort nodeID, [Notification.Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) problems)

###### public void Deactivate()

###### public void Disable()

###### public bool Validate()

###### public void Serialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public void Deserialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public void AfterDeserialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

