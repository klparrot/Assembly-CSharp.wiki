# public class [NetSegmentInstanceGuide](https://github.com/klparrot/Assembly-CSharp/wiki/NetSegmentInstanceGuide)
**Base Class**: [GuideTriggerBase](https://github.com/klparrot/Assembly-CSharp/wiki/GuideTriggerBase)  
**Implements**: [IDataContainer](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)  

## Fields
###### public uint m_buildIndex

###### public ushort m_segmentID

## Methods
###### public void Activate([GuideInfo](https://github.com/klparrot/Assembly-CSharp/wiki/GuideInfo) guideInfo, ushort segmentID)

###### public void Deactivate()

###### public void Disable()

###### public bool Validate()

###### public void Serialize([DataSerializer](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public void Deserialize([DataSerializer](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public void AfterDeserialize([DataSerializer](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

