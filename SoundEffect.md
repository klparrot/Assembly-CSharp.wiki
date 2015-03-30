# [SoundEffect](https://github.com/cities-skylines/Assembly-CSharp/wiki/SoundEffect)
**Base Class**: [EffectInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/EffectInfo)  

## Fields
###### public [AudioInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioInfo) m_audioInfo

###### public float m_range

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_position

## Methods
###### public void PlayEffect([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, [EffectInfo.SpawnArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/EffectInfo.SpawnArea) area, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, float acceleration, float magnitude, [AudioManager.ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo, [AudioGroup](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioGroup) audioGroup)

###### public void PlaySound([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, [AudioManager.ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo, [AudioGroup](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioGroup) audioGroup, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, float range, float volume, float pitch)

###### public bool RequirePlay()

