# [FiremanAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/FiremanAI)
**Base Class**: [ServicePersonAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/ServicePersonAI)  

## Fields
###### public [EffectInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/EffectInfo) m_waterEffect

###### public [UnityEngine.Transform](http://docs.unity3d.com/ScriptReference/Transform.html) m_hoseBone

###### public [UnityEngine.Transform](http://docs.unity3d.com/ScriptReference/Transform.html) m_waterBone

###### private bool m_hasHose

## Methods
###### public void InitializeAI()

###### public void ReleaseAI()

###### public void SetRenderParameters([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [UnityEngine.Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) rotation, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color, bool underground)

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data, [InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public string GetLocalizedStatus(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data, out [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) target)

###### public void CreateInstance(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data)

###### public void LoadInstance(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data)

###### public void ReleaseInstance(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data)

###### public void SimulationStep(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) physicsLodRefPos)

###### public void SetTarget(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) data, ushort targetBuilding)

###### protected void GetBuildingTargetPosition(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, float minSqrDistance)

###### protected bool EnterVehicle(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData)

###### protected bool ArriveAtTarget(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData)

###### protected void ArriveAtDestination(ushort instanceID, ref [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance) citizenData, bool success)

