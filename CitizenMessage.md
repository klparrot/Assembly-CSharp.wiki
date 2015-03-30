# public class [CitizenMessage](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenMessage)
**Base Class**: [MessageBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageBase)  
**Implements**: [IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)  
**Implements**: [IChirperMessage](https://github.com/cities-skylines/ICities/wiki/ICities.IChirperMessage)  

## Fields
###### public string m_messageID

###### public string m_keyID

###### public uint m_senderID

## Constructors
###### public CitizenMessage(uint senderID, string messageID, string keyID)

## Methods
###### public uint GetSenderID()

###### public string GetSenderName()

###### public string GetText()

###### public bool IsSimilarMessage([MessageBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageBase) other)

###### public void Serialize([DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public void Deserialize([DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public void AfterDeserialize([DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

