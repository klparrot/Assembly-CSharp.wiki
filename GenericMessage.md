# public class [GenericMessage](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericMessage)
**Base Class**: [MessageBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageBase)  
**Implements**: [IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)  
**Implements**: [IChirperMessage](https://github.com/cities-skylines/ICities/wiki/ICities.IChirperMessage)  

## Fields
###### public string m_messageID

###### public string m_senderID

###### public uint m_randomID

## Constructors
###### public GenericMessage(string senderID, string messageID, uint randomID)

## Methods
###### public uint GetSenderID()

###### public string GetSenderName()

###### public string GetText()

###### public bool IsSimilarMessage([MessageBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageBase) other)

###### public void Serialize([DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public void Deserialize([DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public void AfterDeserialize([DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

