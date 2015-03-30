# public class [ParticleEffect](https://github.com/cities-skylines/Assembly-CSharp/wiki/ParticleEffect)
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

###### protected [GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) m_effectObject

###### protected [ParticleEffect](https://github.com/cities-skylines/Assembly-CSharp/wiki/ParticleEffect) m_effectComponent

###### protected [ParticleSystem](http://docs.unity3d.com/ScriptReference/ParticleSystem.html) m_particleSystem

###### protected [ParticleSystem[]](http://docs.unity3d.com/ScriptReference/ParticleSystem.html) m_particleSystems

## Methods
###### private void Awake()

###### public void RenderEffect([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, [SpawnArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/EffectInfo.SpawnArea) area, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, float acceleration, float magnitude, float timeDelta, [CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void EmitParticles([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, [SpawnArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/EffectInfo.SpawnArea) area, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, float particlesPerSquare, int probability, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max)

###### public void EmitParticles([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, [Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) matrix, [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) meshData, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, float particlesPerSquare, int probability, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max)

###### public void EmitParticles([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, [Matrix4x4](http://docs.unity3d.com/ScriptReference/Matrix4x4.html) matrix, [Vector4[]](http://docs.unity3d.com/ScriptReference/Vector4.html) positions, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, float particlesPerSquare, int probability, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max)

###### public void EmitParticles([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, [Bezier3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Bezier3) bezier, float halfWidth, float halfHeight, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, float particlesPerSquare, int probability, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max)

###### public void EmitParticles([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) point, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) direction, float radius, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, float particlesPerSquare, int probability, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max)

###### private static [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) GetPerpedicular([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) v)

###### private void LateUpdate()

###### protected void CreateEffect()

###### protected void DestroyEffect()

###### private static [Transform](http://docs.unity3d.com/ScriptReference/Transform.html) GetEffectRoot()

###### public bool RequireRender()

