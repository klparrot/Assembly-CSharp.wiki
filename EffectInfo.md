# [EffectInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/EffectInfo)
**Base Class**: [UnityEngine.MonoBehaviour](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html)  

## Fields
###### private int m_refCount

## Methods
###### public void InitializeEffect()

###### public void ReleaseEffect()

###### public void RenderEffect([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, [EffectInfo.SpawnArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/EffectInfo.SpawnArea) area, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, float acceleration, float magnitude, float timeDelta, [RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void PlayEffect([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, [EffectInfo.SpawnArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/EffectInfo.SpawnArea) area, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, float acceleration, float magnitude, [AudioManager.ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo, [AudioGroup](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioGroup) audioGroup)

###### protected void CreateEffect()

###### protected void DestroyEffect()

###### public bool RequireRender()

###### public bool RequirePlay()

