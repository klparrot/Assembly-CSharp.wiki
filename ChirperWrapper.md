# public class [ChirperWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/ChirperWrapper)
**Implements**: [IChirper](https://github.com/cities-skylines/ICities/wiki/ICities.IChirper)  

## Fields
###### private [MonoBehaviour](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html) m_Container

###### private List\<[IChirperExtension](https://github.com/cities-skylines/ICities/wiki/ICities.IChirperExtension)\> m_ChirperExtensions

## Properties
###### public [IManagers](https://github.com/cities-skylines/ICities/wiki/ICities.IManagers) managers { get; }

###### public [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) builtinChirperPosition { get; set; }

## Constructors
###### public ChirperWrapper([MonoBehaviour](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html) behaviour)

## Methods
###### private void GetImplementations()

###### public void Release()

###### private void OnChirperExtensionsCreated()

###### private void OnChirperExtensionsReleased()

###### internal void OnChirperExtensionsMessagesUpdated()

###### internal void OnChirperExtensionsNewMessage([IChirperMessage](https://github.com/cities-skylines/ICities/wiki/ICities.IChirperMessage) message)

###### internal void OnChirperExtensionsUpdate()

###### public bool DestroyBuiltinChirper()

###### public bool ShowBuiltinChirper(bool show)

###### public bool SetBuiltinChirperFree(bool free)

###### public bool SetBuiltinChirperAnchor([ChirperAnchor](https://github.com/cities-skylines/ICities/wiki/ICities.ChirperAnchor) anchor)

###### private IEnumerator\<[MessageBase[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageBase)\> SimulationGetMessages()

###### private IEnumerator SynchronizeMessagesCoroutine()

###### public void SyncMessages()

###### private IEnumerator SimulationDeleteMessage([IChirperMessage](https://github.com/cities-skylines/ICities/wiki/ICities.IChirperMessage) message)

###### public void DeleteMessage([IChirperMessage](https://github.com/cities-skylines/ICities/wiki/ICities.IChirperMessage) message)

