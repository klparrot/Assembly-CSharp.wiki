# public class [EffectManager](https://github.com/klparrot/Assembly-CSharp/wiki/EffectManager)
**Base Class**: [SimulationManagerBase](https://github.com/klparrot/Assembly-CSharp/wiki/SimulationManagerBase`2)\<[EffectManager](https://github.com/klparrot/Assembly-CSharp/wiki/EffectManager), [EffectProperties](https://github.com/klparrot/Assembly-CSharp/wiki/EffectProperties)\>  
**Implements**: [IAudibleManager](https://github.com/klparrot/Assembly-CSharp/wiki/IAudibleManager)  
**Implements**: [IRenderableManager](https://github.com/klparrot/Assembly-CSharp/wiki/IRenderableManager)  
**Implements**: [ISimulationManager](https://github.com/klparrot/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### private [FastList](https://github.com/klparrot/Assembly-CSharp/wiki/FastList`1)\<[SimulationEvent](https://github.com/klparrot/Assembly-CSharp/wiki/EffectManager.SimulationEvent)\> m_renderEventBuffer

###### private [FastList](https://github.com/klparrot/Assembly-CSharp/wiki/FastList`1)\<[SimulationEvent](https://github.com/klparrot/Assembly-CSharp/wiki/EffectManager.SimulationEvent)\> m_audioEventBuffer

## Methods
###### protected void Awake()

###### protected void EndRenderingImpl([CameraInfo](https://github.com/klparrot/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### private void RenderEvent([CameraInfo](https://github.com/klparrot/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ref [SimulationEvent](https://github.com/klparrot/Assembly-CSharp/wiki/EffectManager.SimulationEvent) e)

###### protected void PlayAudioImpl([ListenerInfo](https://github.com/klparrot/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo)

###### private void PlayEvent([ListenerInfo](https://github.com/klparrot/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo, ref [SimulationEvent](https://github.com/klparrot/Assembly-CSharp/wiki/EffectManager.SimulationEvent) e)

###### public void DispatchEffect([EffectInfo](https://github.com/klparrot/Assembly-CSharp/wiki/EffectInfo) effect, [InstanceID](https://github.com/klparrot/Assembly-CSharp/wiki/InstanceID) instance, [SpawnArea](https://github.com/klparrot/Assembly-CSharp/wiki/EffectInfo.SpawnArea) spawnArea, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, float acceleration, float magnitude, [AudioGroup](https://github.com/klparrot/Assembly-CSharp/wiki/AudioGroup) audioGroup)

###### string ISimulationManager.GetName()

###### [ThreadProfiler](https://github.com/klparrot/Assembly-CSharp/wiki/ThreadProfiler) ISimulationManager.GetSimulationProfiler()

###### void ISimulationManager.SimulationStep(int subStep)

###### string IRenderableManager.GetName()

###### [DrawCallData](https://github.com/klparrot/Assembly-CSharp/wiki/DrawCallData) IRenderableManager.GetDrawCallData()

###### void IRenderableManager.BeginRendering([CameraInfo](https://github.com/klparrot/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.EndRendering([CameraInfo](https://github.com/klparrot/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.BeginOverlay([CameraInfo](https://github.com/klparrot/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.EndOverlay([CameraInfo](https://github.com/klparrot/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.UndergroundOverlay([CameraInfo](https://github.com/klparrot/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IAudibleManager.PlayAudio([ListenerInfo](https://github.com/klparrot/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo)

