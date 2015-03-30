# [MessageManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageManager)
**Base Class**: SimulationManagerBase<[MessageManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageManager), [MessageController](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageController)>  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### private [MessageBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageBase) m_currentMessage

###### private float m_messageTimeout

###### private bool m_canShowMessage

###### private bool m_messageOpened

###### private System.Collections.Generic.Queue<[MessageBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageBase)> m_messageQueue

###### private MessageBase[] m_recentMessages

###### private int m_recentMessageIndex

###### private byte[] m_randomMessageTimers

###### private uint m_lastRandomMessageFrame

###### private System.Collections.Generic.Dictionary<string, [MessageManager.MessageData](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageManager.MessageData)> m_messageData

###### private System.Action m_messagesUpdated

###### private [MessageManager.NewMessageHandler](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageManager.NewMessageHandler) m_newMessages

###### public const int RECENT_MESSAGE_COUNT = 16

###### public const int RANDOM_MESSAGE_COUNT = 24

## Methods
###### public void add_m_messagesUpdated(System.Action value)

###### public void remove_m_messagesUpdated(System.Action value)

###### public void add_m_newMessages([MessageManager.NewMessageHandler](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageManager.NewMessageHandler) value)

###### public void remove_m_newMessages([MessageManager.NewMessageHandler](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageManager.NewMessageHandler) value)

###### protected void Awake()

###### public void InitializeProperties([MessageController](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageController) properties)

###### public void DestroyProperties([MessageController](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageController) properties)

###### private void MessagesUpdated()

###### private void Update()

###### private void ShowMessagePanel([MessageBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageBase) message)

###### public void TryCreateMessage([MessageInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageInfo) info, uint senderID)

###### public void TryCreateMessage(string id, string key, uint senderID)

###### public void TryCreateDistrictMessage(string id, string key, byte districtID)

###### private void TryCreateMessage(string firstID, string repeatID, string key, uint senderID)

###### private void TryCreateDistrictMessage(string firstID, string repeatID, string key, byte districtID)

###### private void CreateMessage(string id, string key, uint senderID)

###### private uint GetRandomCitizenID([Notification.Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) problem)

###### private uint GetRandomCitizenID(byte district)

###### public uint GetRandomResidentID()

###### private uint GetRandomCitizenID(uint units, [CitizenUnit.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenUnit.Flags) flag)

###### public void QueueMessage([MessageBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageBase) message)

###### public void DeleteMessage([ICities.IChirperMessage](https://github.com/cities-skylines/ICities/wiki/ICities.IChirperMessage) message)

###### public MessageBase[] GetRecentMessages()

###### protected void SimulationStepImpl(int subStep)

###### private bool IsSimilarMessage([MessageBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageBase) message1, [MessageBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageBase) message2)

###### private bool IsSimilarMessage([MessageBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageBase) message, string id, string key)

###### private bool CheckRandomMessage(int index, out string id, out int delay, out [Notification.Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) problem)

###### public void GetData(FastList<[ColossalFramework.IO.IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)> data)

###### public void UpdateData([SimulationManager.UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### private void <UpdateData>m__144()

###### string ISimulationManager.GetName()

###### [ThreadProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadProfiler) ISimulationManager.GetSimulationProfiler()

###### void ISimulationManager.SimulationStep(int subStep)

