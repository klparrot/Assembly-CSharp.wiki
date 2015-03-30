# [ParticleEffect](https://github.com/cities-skylines/Assembly-CSharp/wiki/ParticleEffect)
**Base Class**: [EffectInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/EffectInfo)  

## Fields
###### public bool m_useSimulationTime

###### public bool m_canUseMeshData

###### public bool m_canUsePositions

###### public bool m_canUseBezier

###### public float m_maxVisibilityDistance

###### public float m_minLifeTime

###### public float m_maxLifeTime

###### public float m_minStartSpeed

###### public float m_maxStartSpeed

###### public float m_minSpawnAngle

###### public float m_maxSpawnAngle

###### protected [UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) m_effectObject

###### protected [ParticleEffect](https://github.com/cities-skylines/Assembly-CSharp/wiki/ParticleEffect) m_effectComponent

###### protected [UnityEngine.ParticleSystem](http://docs.unity3d.com/ScriptReference/ParticleSystem.html) m_particleSystem

###### protected [UnityEngine.ParticleSystem[]](http://docs.unity3d.com/ScriptReference/ParticleSystem.html) m_particleSystems

## Methods
###### private void Awake()

###### public void RenderEffect([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, [EffectInfo.SpawnArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/EffectInfo.SpawnArea) area, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, float acceleration, float magnitude, float timeDelta, [RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void EmitParticles([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, [EffectInfo.SpawnArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/EffectInfo.SpawnArea) area, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, float particlesPerSquare, int probability, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max)

###### public void EmitParticles([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, [UnityEngine.Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) matrix, [RenderGroup.MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) meshData, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, float particlesPerSquare, int probability, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max)

###### public void EmitParticles([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, [UnityEngine.Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) matrix, [UnityEngine.Vector4[]](http://docs.unity3d.com/ScriptReference/Vector4.html) positions, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, float particlesPerSquare, int probability, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max)

###### public void EmitParticles([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, [ColossalFramework.Math.Bezier3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Bezier3) bezier, float halfWidth, float halfHeight, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, float particlesPerSquare, int probability, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max)

###### public void EmitParticles([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) point, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction, float radius, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, float particlesPerSquare, int probability, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max)

###### private static [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) GetPerpedicular([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) v)

###### private void LateUpdate()

###### protected void CreateEffect()

###### protected void DestroyEffect()

###### private static [UnityEngine.Transform](http://docs.unity3d.com/ScriptReference/Transform.html) GetEffectRoot()

###### public bool RequireRender()

