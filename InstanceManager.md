# [InstanceManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceManager)
**Base Class**: SimulationManagerBase<[InstanceManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceManager), [InstanceProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceProperties)>  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### private [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) m_selectedInstance

###### private [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) m_followedInstance

###### private System.Collections.Generic.Dictionary<[InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID), string> m_names

###### private object m_lock

###### private [InstanceManager.ChangeAction](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceManager.ChangeAction) m_instanceChanged

## Methods
###### public void add_m_instanceChanged([InstanceManager.ChangeAction](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceManager.ChangeAction) value)

###### public void remove_m_instanceChanged([InstanceManager.ChangeAction](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceManager.ChangeAction) value)

###### protected void Awake()

###### public void ReleaseInstance([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id)

###### public void ChangeInstance([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) oldID, [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) newID)

###### public void SetName([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, string newName)

###### public void ResetNames()

###### public void GetData(FastList<[ColossalFramework.IO.IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)> data)

###### public bool SelectInstance([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id)

###### public bool FollowInstance([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id)

###### public string GetName([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id)

###### public static [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) GetLocation([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id)

###### public static bool GetPosition([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, out [UnityEngine.Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) rotation, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) size)

###### public static bool IsValid([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id)

###### string ISimulationManager.GetName()

###### [ThreadProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadProfiler) ISimulationManager.GetSimulationProfiler()

###### void ISimulationManager.SimulationStep(int subStep)

