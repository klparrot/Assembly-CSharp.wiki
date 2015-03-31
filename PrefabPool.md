# public class [PrefabPool](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabPool)
**Base Class**: [MonoBehaviour](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html)  

## Fields
###### public [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) m_prefabInfo

###### public Dictionary\<[InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID), [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo)\> m_buffer

###### public [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo)\> m_freeInstances

###### public int m_targetCount

###### public static int m_canCreateInstances

## Constructors
###### static PrefabPool()

## Methods
###### public void Initialize([PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) prefabInfo)

###### public void Release()

###### public T ObtainPrefabInstance([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, int maxCount)

###### public void ReleasePrefabInstance([PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) instance)

###### public void TryDestroyFreeInstance()

