# sealed class [ChangeAction](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceManager.ChangeAction)
**Base Class**: MulticastDelegate  
**Implements**: ICloneable  
**Implements**: ISerializable  

## Constructors
###### public ChangeAction(object object, IntPtr method)

## Methods
###### public void Invoke([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) oldId, [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) newID)

###### public IAsyncResult BeginInvoke([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) oldId, [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) newID, AsyncCallback callback, object object)

###### public void EndInvoke(IAsyncResult result)

