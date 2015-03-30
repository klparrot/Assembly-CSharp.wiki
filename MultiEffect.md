# [MultiEffect](https://github.com/cities-skylines/Assembly-CSharp/wiki/MultiEffect)
**Base Class**: [EffectInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/EffectInfo)  

## Fields
###### public MultiEffect.SubEffect[] m_effects

###### public float m_duration

###### public bool m_useSimulationTime

## Methods
###### public void RenderEffect([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, [EffectInfo.SpawnArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/EffectInfo.SpawnArea) area, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, float acceleration, float magnitude, float timeDelta, [RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void PlayEffect([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, [EffectInfo.SpawnArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/EffectInfo.SpawnArea) area, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, float acceleration, float magnitude, [AudioManager.ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo, [AudioGroup](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioGroup) audioGroup)

###### protected void CreateEffect()

###### protected void DestroyEffect()

###### public bool RequireRender()

###### public bool RequirePlay()

