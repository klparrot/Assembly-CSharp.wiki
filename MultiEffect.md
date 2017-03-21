# public class [MultiEffect](https://github.com/klparrot/Assembly-CSharp/wiki/MultiEffect)
**Base Class**: [EffectInfo](https://github.com/klparrot/Assembly-CSharp/wiki/EffectInfo)  

## Fields
###### public [SubEffect[]](https://github.com/klparrot/Assembly-CSharp/wiki/MultiEffect.SubEffect) m_effects

###### public float m_duration

###### public bool m_useSimulationTime

## Methods
###### public void RenderEffect([InstanceID](https://github.com/klparrot/Assembly-CSharp/wiki/InstanceID) id, [SpawnArea](https://github.com/klparrot/Assembly-CSharp/wiki/EffectInfo.SpawnArea) area, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, float acceleration, float magnitude, float timeDelta, [CameraInfo](https://github.com/klparrot/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void PlayEffect([InstanceID](https://github.com/klparrot/Assembly-CSharp/wiki/InstanceID) id, [SpawnArea](https://github.com/klparrot/Assembly-CSharp/wiki/EffectInfo.SpawnArea) area, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, float acceleration, float magnitude, [ListenerInfo](https://github.com/klparrot/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo, [AudioGroup](https://github.com/klparrot/Assembly-CSharp/wiki/AudioGroup) audioGroup)

###### protected void CreateEffect()

###### protected void DestroyEffect()

###### public bool RequireRender()

###### public bool RequirePlay()

