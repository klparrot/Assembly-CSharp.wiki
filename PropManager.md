# public class [PropManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropManager)
**Base Class**: [SimulationManagerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManagerBase`2)\<[PropManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropManager), [PropProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropProperties)\>  
**Implements**: [IRenderableManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IRenderableManager)  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  
**Implements**: [ITerrainManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ITerrainManager)  

## Fields
###### public int m_propCount

###### public int m_infoCount

###### public [Array16](https://github.com/cities-skylines/Assembly-CSharp/wiki/Array16`1)\<[PropInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInstance)\> m_props

###### public ulong[] m_updatedProps

###### public bool m_propsUpdated

###### public ushort[] m_propGrid

###### public [MaterialPropertyBlock](http://docs.unity3d.com/ScriptReference/MaterialPropertyBlock.html) m_materialBlock

###### public int ID_Color

###### public int ID_ObjectIndex

###### public int[] ID_PropLocation

###### public int[] ID_PropObjectIndex

###### public int[] ID_PropColor

###### public int ID_HeightMap

###### public int ID_HeightMapping

###### public int ID_SurfaceMapping

###### public int ID_MarkerAlpha

###### public int ID_MainTex

###### public int ID_XYSMap

###### public int ID_ACIMap

###### public [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_lodRgbAtlas

###### public [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_lodXysAtlas

###### public [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_lodAciAtlas

###### private ushort[] m_automaticProps

###### private bool m_automaticPropsDirty

###### private float m_markerAlpha

###### private int m_propLayer

###### private int m_markerLayer

###### private bool m_markersVisible

###### public const float PROPGRID_CELL_SIZE = 64

###### public const int PROPGRID_RESOLUTION = 270

###### public const int MAX_PROP_COUNT = 65536

###### public const int MAX_MAP_PROPS = 50000

###### public const int MAX_ASSET_PROPS = 64

## Properties
###### public bool MarkersVisible { get; set; }

## Methods
###### protected void Awake()

###### private void OnDestroy()

###### public void InitializeProperties([PropProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropProperties) properties)

###### public void DestroyProperties([PropProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropProperties) properties)

###### private void Update()

###### public void InitRenderData()

###### private IEnumerator InitRenderDataImpl()

###### protected void BeginRenderingImpl([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void EndRenderingImpl([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public float SampleSmoothHeight([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos)

###### public bool CheckLimits()

###### public bool CreateProp(out ushort prop, ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) randomizer, [PropInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo) info, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float angle, bool single)

###### public void ReleaseProp(ushort prop)

###### private void InitializeProp(ushort prop, ref [PropInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInstance) data, bool assetEditor)

###### private void ReleasePropImplementation(ushort prop, ref [PropInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInstance) data)

###### private void UpdateProp(ushort prop)

###### public void UpdateProps(float minX, float minZ, float maxX, float maxZ)

###### public void UpdatePropRenderer(ushort prop, bool updateGroup)

###### public bool OverlapQuad([Quad2](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Quad2) quad, float minY, float maxY, int layer, ushort ignoreProp)

###### public bool RayCast([Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) ray, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Layer](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Layer) itemLayers, [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInstance.Flags) ignoreFlags, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) hit, out ushort propIndex)

###### private static int GetPropIndex([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service)

###### public [PropInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PropInfo) GetRandomPropInfo(ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) r, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service)

###### private void RefreshAutomaticProps()

###### protected void SimulationStepImpl(int subStep)

###### public void TerrainUpdated([TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) heightArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) surfaceArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) zoneArea)

###### public void AfterTerrainUpdate([TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) heightArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) surfaceArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) zoneArea)

###### public bool CalculateGroupData(int groupX, int groupZ, int layer, ref int vertexCount, ref int triangleCount, ref int objectCount, ref [VertexArrays](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.VertexArrays) vertexArrays)

###### public void PopulateGroupData(int groupX, int groupZ, int layer, ref int vertexIndex, ref int triangleIndex, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) groupPosition, [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) data, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max, ref float maxRenderDistance, ref float maxInstanceDistance, ref bool requireSurfaceMaps)

###### public void UpdateData([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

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

