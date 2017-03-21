# public class [MessageBase](https://github.com/klparrot/Assembly-CSharp/wiki/MessageBase)
**Implements**: [IDataContainer](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)  
**Implements**: [IChirperMessage](https://github.com/klparrot/ICities/wiki/ICities.IChirperMessage)  

## Properties
###### public string senderName { get; }

###### public string text { get; }

###### public uint senderID { get; }

## Methods
###### public string GetSenderName()

###### public string GetText()

###### public uint GetSenderID()

###### public bool IsSimilarMessage([MessageBase](https://github.com/klparrot/Assembly-CSharp/wiki/MessageBase) other)

###### public void Serialize([DataSerializer](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public void Deserialize([DataSerializer](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public void AfterDeserialize([DataSerializer](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

