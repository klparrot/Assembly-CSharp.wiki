# sealed class [NewMessageHandler](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageManager.NewMessageHandler)
**Base Class**: MulticastDelegate  
**Implements**: ICloneable  
**Implements**: ISerializable  

## Constructors
###### public NewMessageHandler(object object, IntPtr method)

## Methods
###### public void Invoke([IChirperMessage](https://github.com/cities-skylines/ICities/wiki/ICities.IChirperMessage) message)

###### public IAsyncResult BeginInvoke([IChirperMessage](https://github.com/cities-skylines/ICities/wiki/ICities.IChirperMessage) message, AsyncCallback callback, object object)

###### public void EndInvoke(IAsyncResult result)

