# [PrefabPool](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabPool)
**Base Class**: [UnityEngine.MonoBehaviour](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html)  

## Fields
###### public [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) m_prefabInfo

###### public System.Collections.Generic.Dictionary<[InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID), [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo)> m_buffer

###### public FastList<[PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo)> m_freeInstances

###### public int m_targetCount

###### public static int m_canCreateInstances

## Methods
###### public void Initialize([PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) prefabInfo)

###### public void Release()

###### public T ObtainPrefabInstance([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, int maxCount)

###### public void ReleasePrefabInstance([PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo) instance)

###### public void TryDestroyFreeInstance()

