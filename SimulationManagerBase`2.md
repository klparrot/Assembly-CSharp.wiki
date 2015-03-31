# public abstract class [SimulationManagerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManagerBase`2)\<Manager, Properties\>
**Base Class**: Singleton\<Manager\>  

## Fields
###### public [ThreadProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadProfiler) m_simulationProfiler

###### public [DrawCallData](https://github.com/cities-skylines/Assembly-CSharp/wiki/DrawCallData) m_drawCallData

###### public Properties m_properties

###### private string m_sampleName

## Methods
###### public string GetName()

###### public [ThreadProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadProfiler) GetSimulationProfiler()

###### public [DrawCallData](https://github.com/cities-skylines/Assembly-CSharp/wiki/DrawCallData) GetDrawCallData()

###### protected void Awake()

###### protected void BeginRenderingImpl([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void EndRenderingImpl([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void BeginOverlayImpl([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void EndOverlayImpl([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void UndergroundOverlayImpl([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void PlayAudioImpl([ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo)

###### public void BeginRendering([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void EndRendering([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void BeginOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void EndOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void UndergroundOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void PlayAudio([ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo)

###### public void InitializeProperties(Properties properties)

###### public void DestroyProperties(Properties properties)

###### public void InitRenderData()

###### protected void SimulationStepImpl(int subStep)

###### public void SimulationStep(int subStep)

###### public void UpdateData([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### public void LateUpdateData([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### public void GetData([FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)\> data)

###### public bool CalculateGroupData(int groupX, int groupZ, int layer, ref int vertexCount, ref int triangleCount, ref int objectCount, ref [VertexArrays](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.VertexArrays) vertexArrays)

###### public void PopulateGroupData(int groupX, int groupZ, int layer, ref int vertexIndex, ref int triangleIndex, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) groupPosition, [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) data, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max, ref float maxRenderDistance, ref float maxInstanceDistance, ref bool requireSurfaceMaps)

###### public void TerrainUpdated([TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) heightArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) surfaceArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) zoneArea)

###### public void AfterTerrainUpdate([TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) heightArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) surfaceArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) zoneArea)

