# [GenericMessage](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericMessage)
**Base Class**: [MessageBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageBase)  
**Implements**: [ColossalFramework.IO.IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)  
**Implements**: [ICities.IChirperMessage](https://github.com/cities-skylines/ICities/wiki/ICities.IChirperMessage)  

## Fields
###### public string m_messageID

###### public string m_senderID

###### public uint m_randomID

## Methods
###### public uint GetSenderID()

###### public string GetSenderName()

###### public string GetText()

###### public bool IsSimilarMessage([MessageBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageBase) other)

###### public void Serialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public void Deserialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public void AfterDeserialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

