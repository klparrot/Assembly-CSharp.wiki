# public class [InstanceManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceManager)
**Base Class**: [SimulationManagerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManagerBase`2)\<[InstanceManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceManager), [InstanceProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceProperties)\>  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### private [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) m_selectedInstance

###### private [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) m_followedInstance

###### private Dictionary\<[InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID), string\> m_names

###### private object m_lock

###### private [ChangeAction](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceManager.ChangeAction) m_instanceChanged

## Methods
###### protected void Awake()

###### public void ReleaseInstance([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id)

###### public void ChangeInstance([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) oldID, [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) newID)

###### public void SetName([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, string newName)

###### public void ResetNames()

###### public void GetData([FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)\> data)

###### public bool SelectInstance([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id)

###### public bool FollowInstance([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id)

###### public string GetName([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id)

###### public static [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) GetLocation([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id)

###### public static bool GetPosition([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, out [Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) rotation, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) size)

###### public static bool IsValid([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id)

###### string ISimulationManager.GetName()

###### [ThreadProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadProfiler) ISimulationManager.GetSimulationProfiler()

###### void ISimulationManager.SimulationStep(int subStep)

