# [MessageBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageBase)
**Implements**: [ColossalFramework.IO.IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)  
**Implements**: [ICities.IChirperMessage](https://github.com/cities-skylines/ICities/wiki/ICities.IChirperMessage)  

## Properties
###### public string senderName { get; }

###### public string text { get; }

###### public uint senderID { get; }

## Methods
###### public string GetSenderName()

###### public string GetText()

###### public uint GetSenderID()

###### public bool IsSimilarMessage([MessageBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageBase) other)

###### public void Serialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public void Deserialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public void AfterDeserialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

