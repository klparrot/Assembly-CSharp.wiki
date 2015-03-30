# public class [NetNodeInstanceGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNodeInstanceGuide)
**Base Class**: [GuideTriggerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideTriggerBase)  
**Implements**: [IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)  

## Fields
###### public [Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) m_problems

###### public uint m_buildIndex

###### public ushort m_nodeID

## Methods
###### public void Activate([GuideInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideInfo) guideInfo, ushort nodeID, [Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) problems)

###### public void Deactivate()

###### public void Disable()

###### public bool Validate()

###### public void Serialize([DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public void Deserialize([DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public void AfterDeserialize([DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

