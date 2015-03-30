# [TreeManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeManager)
**Base Class**: SimulationManagerBase\<[TreeManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeManager), [TreeProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeProperties)\>  
**Implements**: [IRenderableManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IRenderableManager)  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  
**Implements**: [ITerrainManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ITerrainManager)  

## Fields
###### public int m_treeCount

###### public int m_infoCount

###### public RenderTexture m_renderDiffuseTexture

###### public RenderTexture m_renderXycaTexture

###### public RenderTexture m_renderShadowTexture

###### public Array32\<[TreeInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeInstance)\> m_trees

###### public ulong[] m_updatedTrees

###### public bool m_treesUpdated

###### public uint[] m_treeGrid

###### public MaterialPropertyBlock m_materialBlock

###### public int ID_XYCAMap

###### public int ID_ShadowAMap

###### public int ID_ShadowMatrix

###### public int ID_Color

###### public int ID_TileRect

###### public int[] ID_TreeLocation

###### public int[] ID_TreeColor

###### public int m_treeLayer

###### private int m_renderPass

###### private Camera m_renderCamera

###### private [CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) m_cameraInfo

###### private Quaternion m_lastShadowRotation

###### private Quaternion m_lastCameraRotation

###### public const float TREEGRID_CELL_SIZE = 32

###### public const int TREEGRID_RESOLUTION = 540

###### public const int MAX_TREE_COUNT = 262144

###### public const int MAX_MAP_TREES = 250000

###### public const int MAX_ASSET_TREES = 64

## Methods
###### protected void Awake()

###### public void InitializeProperties([TreeProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeProperties) properties)

###### public void DestroyProperties([TreeProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeProperties) properties)

###### private void OnDestroy()

###### public void InitRenderData()

###### private IEnumerator InitRenderDataImpl()

###### private void OnPostRender()

###### protected void BeginRenderingImpl([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void EndRenderingImpl([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public float SampleSmoothHeight(Vector3 worldPos)

###### public bool CheckLimits()

###### public bool CreateTree(out uint tree, ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) randomizer, [TreeInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeInfo) info, Vector3 position, bool single)

###### public void ReleaseTree(uint tree)

###### private void InitializeTree(uint tree, ref [TreeInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeInstance) data, bool assetEditor)

###### private void ReleaseTreeImplementation(uint tree, ref [TreeInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeInstance) data)

###### private void UpdateTree(uint tree)

###### public void UpdateTrees(float minX, float minZ, float maxX, float maxZ)

###### public void UpdateTreeRenderer(uint tree, bool updateGroup)

###### public bool OverlapQuad([Quad2](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Quad2) quad, float minY, float maxY, int layer, uint ignoreTree)

###### public bool RayCast([Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) ray, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Layer](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Layer) itemLayers, [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/TreeInstance.Flags) ignoreFlags, out Vector3 hit, out uint treeIndex)

###### protected void SimulationStepImpl(int subStep)

###### public void TerrainUpdated([TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) heightArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) surfaceArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) zoneArea)

###### public void AfterTerrainUpdate([TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) heightArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) surfaceArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) zoneArea)

###### public void CalculateAreaHeight(float minX, float minZ, float maxX, float maxZ, out int num, out float min, out float avg, out float max)

###### public bool CalculateGroupData(int groupX, int groupZ, int layer, ref int vertexCount, ref int triangleCount, ref int objectCount, ref [VertexArrays](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.VertexArrays) vertexArrays)

###### public void PopulateGroupData(int groupX, int groupZ, int layer, ref int vertexIndex, ref int triangleIndex, Vector3 groupPosition, [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) data, ref Vector3 min, ref Vector3 max, ref float maxRenderDistance, ref float maxInstanceDistance, ref bool requireSurfaceMaps)

###### public void UpdateData([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### public void GetData(FastList\<[IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)\> data)

###### private void <UpdateData>m__14E()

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

