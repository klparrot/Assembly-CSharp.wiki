# [ChirperWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/ChirperWrapper)
**Implements**: [ICities.IChirper](https://github.com/cities-skylines/ICities/wiki/ICities.IChirper)  

## Fields
###### private [UnityEngine.MonoBehaviour](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html) m_Container

###### private System.Collections.Generic.List<[ICities.IChirperExtension](https://github.com/cities-skylines/ICities/wiki/ICities.IChirperExtension)> m_ChirperExtensions

## Properties
###### public [ICities.IManagers](https://github.com/cities-skylines/ICities/wiki/ICities.IManagers) managers { get; }

###### public [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) builtinChirperPosition { get; set; }

## Methods
###### private void GetImplementations()

###### public void Release()

###### private void OnChirperExtensionsCreated()

###### private void OnChirperExtensionsReleased()

###### void OnChirperExtensionsMessagesUpdated()

###### void OnChirperExtensionsNewMessage([ICities.IChirperMessage](https://github.com/cities-skylines/ICities/wiki/ICities.IChirperMessage) message)

###### void OnChirperExtensionsUpdate()

###### public bool DestroyBuiltinChirper()

###### public bool ShowBuiltinChirper(bool show)

###### public bool SetBuiltinChirperFree(bool free)

###### public bool SetBuiltinChirperAnchor([ICities.ChirperAnchor](https://github.com/cities-skylines/ICities/wiki/ICities.ChirperAnchor) anchor)

###### private System.Collections.Generic.IEnumerator<MessageBase[]> SimulationGetMessages()

###### private System.Collections.IEnumerator SynchronizeMessagesCoroutine()

###### public void SyncMessages()

###### private System.Collections.IEnumerator SimulationDeleteMessage([ICities.IChirperMessage](https://github.com/cities-skylines/ICities/wiki/ICities.IChirperMessage) message)

###### public void DeleteMessage([ICities.IChirperMessage](https://github.com/cities-skylines/ICities/wiki/ICities.IChirperMessage) message)

