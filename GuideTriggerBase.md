# public class [GuideTriggerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideTriggerBase)
**Implements**: [IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)  

## Fields
###### public uint m_nextRepeat

###### public uint m_activationFrame

###### public byte m_activationCount

###### public byte m_displayCount

###### public bool m_disabled

## Methods
###### protected bool CanActivate([GuideInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideInfo) guideInfo)

###### protected void Activate([GuideInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideInfo) guideInfo, [ActivationInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/GuideTriggerBase.ActivationInfo) activationInfo)

###### public void Deactivate()

###### public void Disable()

###### public IEnumerator Disable_Action()

###### public bool Validate()

###### public void Serialize([DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public void Deserialize([DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public void AfterDeserialize([DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

