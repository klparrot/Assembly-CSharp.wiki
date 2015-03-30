# [EffectManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/EffectManager)
**Base Class**: SimulationManagerBase<[EffectManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/EffectManager), [EffectProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/EffectProperties)>  
**Implements**: [IAudibleManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IAudibleManager)  
**Implements**: [IRenderableManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IRenderableManager)  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### private FastList<[EffectManager.SimulationEvent](https://github.com/cities-skylines/Assembly-CSharp/wiki/EffectManager.SimulationEvent)> m_renderEventBuffer

###### private FastList<[EffectManager.SimulationEvent](https://github.com/cities-skylines/Assembly-CSharp/wiki/EffectManager.SimulationEvent)> m_audioEventBuffer

## Methods
###### protected void Awake()

###### protected void EndRenderingImpl([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### private void RenderEvent([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ref [EffectManager.SimulationEvent](https://github.com/cities-skylines/Assembly-CSharp/wiki/EffectManager.SimulationEvent) e)

###### protected void PlayAudioImpl([AudioManager.ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo)

###### private void PlayEvent([AudioManager.ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo, ref [EffectManager.SimulationEvent](https://github.com/cities-skylines/Assembly-CSharp/wiki/EffectManager.SimulationEvent) e)

###### public void DispatchEffect([EffectInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/EffectInfo) effect, [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) instance, [EffectInfo.SpawnArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/EffectInfo.SpawnArea) spawnArea, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, float acceleration, float magnitude, [AudioGroup](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioGroup) audioGroup)

###### string ISimulationManager.GetName()

###### [ThreadProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadProfiler) ISimulationManager.GetSimulationProfiler()

###### void ISimulationManager.SimulationStep(int subStep)

###### string IRenderableManager.GetName()

###### [DrawCallData](https://github.com/cities-skylines/Assembly-CSharp/wiki/DrawCallData) IRenderableManager.GetDrawCallData()

###### void IRenderableManager.BeginRendering([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.EndRendering([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.BeginOverlay([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.EndOverlay([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.UndergroundOverlay([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IAudibleManager.PlayAudio([AudioManager.ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo)

