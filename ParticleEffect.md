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

###### protected GameObject m_effectObject

###### protected [ParticleEffect](https://github.com/cities-skylines/Assembly-CSharp/wiki/ParticleEffect) m_effectComponent

###### protected ParticleSystem m_particleSystem

###### protected ParticleSystem[] m_particleSystems

## Methods
###### private void Awake()

###### public void RenderEffect([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, [SpawnArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/EffectInfo.SpawnArea) area, Vector3 velocity, float acceleration, float magnitude, float timeDelta, [CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void EmitParticles([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, [SpawnArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/EffectInfo.SpawnArea) area, Vector3 velocity, float particlesPerSquare, int probability, ref Vector3 min, ref Vector3 max)

###### public void EmitParticles([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, Matrix4x4 matrix, [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) meshData, Vector3 velocity, float particlesPerSquare, int probability, ref Vector3 min, ref Vector3 max)

###### public void EmitParticles([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, Matrix4x4 matrix, Vector4[] positions, Vector3 velocity, float particlesPerSquare, int probability, ref Vector3 min, ref Vector3 max)

###### public void EmitParticles([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, [Bezier3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Bezier3) bezier, float halfWidth, float halfHeight, Vector3 velocity, float particlesPerSquare, int probability, ref Vector3 min, ref Vector3 max)

###### public void EmitParticles([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, Vector3 point, Vector3 direction, float radius, Vector3 velocity, float particlesPerSquare, int probability, ref Vector3 min, ref Vector3 max)

###### private static Vector3 GetPerpedicular(Vector3 v)

###### private void LateUpdate()

###### protected void CreateEffect()

###### protected void DestroyEffect()

###### private static Transform GetEffectRoot()

###### public bool RequireRender()

