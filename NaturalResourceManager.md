# [NaturalResourceManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/NaturalResourceManager)
**Base Class**: SimulationManagerBase<[NaturalResourceManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/NaturalResourceManager), [NaturalResourceProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/NaturalResourceProperties)>  
**Implements**: [IRenderableManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IRenderableManager)  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### public NaturalResourceManager.ResourceCell[] m_naturalResources

###### public NaturalResourceManager.AreaCell[] m_areaResources

###### public [NaturalResourceManager.AreaCell](https://github.com/cities-skylines/Assembly-CSharp/wiki/NaturalResourceManager.AreaCell) m_usedResources

###### public [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_resourceTexture

###### private int[] m_modifiedX1

###### private int[] m_modifiedX2

###### private bool m_modified

###### private int m_tempPollutionDisposeRate

###### private int m_finalPollutionDisposeRate

###### public const float RESOURCEGRID_CELL_SIZE = 33,75

###### public const int RESOURCEGRID_RESOLUTION = 512

## Methods
###### protected void Awake()

###### private void OnDestroy()

###### protected void EndRenderingImpl([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### private void UpdateTexture()

###### private void AddResource(int x, int z, int multiplier, ref int ore, ref int oil, ref int sand, ref int fertility, ref int forest, ref int pollution, ref int water)

###### public float CalculateForestProximity([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float radius)

###### public void AreaModified(int minX, int minZ, int maxX, int maxZ)

###### public void TreesModified([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position)

###### private static int CountAndModify(ref byte data, ref int deltaBuffer, ref int resultDelta, int cellDelta)

###### private static int CountAndKeep(ref byte data, ref int deltaBuffer, ref int resultDelta, int cellDelta)

###### public int CountResource([NaturalResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/NaturalResourceManager.Resource) resource, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float radius)

###### private int CountResource([NaturalResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/NaturalResourceManager.Resource) resource, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float radius, int cellDelta, out int numCells, out int totalCells, out int resultDelta)

###### public int TryFetchResource([NaturalResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/NaturalResourceManager.Resource) resource, int rate, int max, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float radius)

###### public int TryDumpResource([NaturalResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/NaturalResourceManager.Resource) resource, int rate, int max, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float radius)

###### public void CheckPollution([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, out byte groundPollution)

###### public void AddPollutionDisposeRate(int delta)

###### protected void SimulationStepImpl(int subStep)

###### private void SimulationStepImpl2(uint simulationFrame)

###### private static void AddAreaResources(ref [NaturalResourceManager.AreaCell](https://github.com/cities-skylines/Assembly-CSharp/wiki/NaturalResourceManager.AreaCell) areaCell, ref [NaturalResourceManager.ResourceCell](https://github.com/cities-skylines/Assembly-CSharp/wiki/NaturalResourceManager.ResourceCell) resourceCell, int water)

###### private static void ApplyAreaResources(ref [NaturalResourceManager.AreaCell](https://github.com/cities-skylines/Assembly-CSharp/wiki/NaturalResourceManager.AreaCell) areaCell)

###### public void GetTileResources(int x, int z, out uint ore, out uint oil, out uint forest, out uint fertility, out uint water)

###### private void GetTileResourcesImpl(int x, int z, ref uint ore, ref uint oil, ref uint forest, ref uint fertility, ref uint water)

###### private void GetTileResourcesImpl(ref [NaturalResourceManager.AreaCell](https://github.com/cities-skylines/Assembly-CSharp/wiki/NaturalResourceManager.AreaCell) cell, ref uint ore, ref uint oil, ref uint forest, ref uint fertility, ref uint water)

###### public void CalculateUnlockedResources(out uint ore, out uint oil, out uint forest, out uint fertility, out uint water)

###### public void CalculateUnlockableResources(out uint ore, out uint oil, out uint forest, out uint fertility, out uint water)

###### public void CalculateTotalResources(out uint ore, out uint oil, out uint forest, out uint fertility, out uint water)

###### public void CalculateUsedResources(out uint ore, out uint oil, out uint forest, out uint fertility)

###### public void GetData(FastList<[ColossalFramework.IO.IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)> data)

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

