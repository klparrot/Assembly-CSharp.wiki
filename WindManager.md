# public class [WindManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/WindManager)
**Base Class**: [SimulationManagerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManagerBase`2)\<[WindManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/WindManager), [WindProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/WindProperties)\>  
**Implements**: [IRenderableManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IRenderableManager)  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  
**Implements**: [ITerrainManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ITerrainManager)  

## Fields
###### public [WindCell[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/WindManager.WindCell) m_windGrid

###### public [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_windTexture

###### public float m_windDirection

###### public float m_targetDirection

###### public float m_changeSpeed

###### private int[] m_modifiedX1

###### private int[] m_modifiedX2

###### private bool m_modified

###### private bool m_windMapVisible

###### private [Transform](http://docs.unity3d.com/ScriptReference/Transform.html) m_windZone

###### public const float WINDGRID_CELL_SIZE = 135

###### public const int WINDGRID_RESOLUTION = 128

## Properties
###### public bool WindMapVisible { get; set; }

## Methods
###### protected void Awake()

###### public void InitializeProperties([WindProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/WindProperties) properties)

###### public void DestroyProperties([WindProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/WindProperties) properties)

###### private void OnDestroy()

###### private void Update()

###### protected void EndRenderingImpl([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### private void UpdateTexture()

###### public void AreaModified(int minX, int minZ, int maxX, int maxZ)

###### public float SampleWindSpeed([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos)

###### public float GetWindSpeed([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos)

###### protected void SimulationStepImpl(int subStep)

###### private ushort CalculateSelfHeight(int x, int z)

###### private ushort CalculateTotalHeight(int x, int z)

###### public void AfterTerrainUpdate([TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) heightArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) surfaceArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) zoneArea)

###### public void GetData([FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)\> data)

###### string ISimulationManager.GetName()

###### [ThreadProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadProfiler) ISimulationManager.GetSimulationProfiler()

###### void ISimulationManager.SimulationStep(int subStep)

###### string IRenderableManager.GetName()

###### [DrawCallData](https://github.com/cities-skylines/Assembly-CSharp/wiki/DrawCallData) IRenderableManager.GetDrawCallData()

###### void IRenderableManager.BeginRendering([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.EndRendering([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.BeginOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.EndOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.UndergroundOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

