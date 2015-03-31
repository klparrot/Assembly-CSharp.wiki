# public class [NetManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetManager)
**Base Class**: [SimulationManagerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManagerBase`2)\<[NetManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetManager), [NetProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetProperties)\>  
**Implements**: [IRenderableManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IRenderableManager)  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  
**Implements**: [ITerrainManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ITerrainManager)  

## Fields
###### public int m_nodeCount

###### public int m_segmentCount

###### public int m_laneCount

###### public int m_infoCount

###### public [Array16](https://github.com/cities-skylines/Assembly-CSharp/wiki/Array16`1)\<[NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode)\> m_nodes

###### public [Array16](https://github.com/cities-skylines/Assembly-CSharp/wiki/Array16`1)\<[NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment)\> m_segments

###### public [Array32](https://github.com/cities-skylines/Assembly-CSharp/wiki/Array32`1)\<[NetLane](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetLane)\> m_lanes

###### public ulong[] m_updatedNodes

###### public ulong[] m_updatedSegments

###### public bool m_nodesUpdated

###### public bool m_segmentsUpdated

###### public ushort[] m_nodeGrid

###### public ushort[] m_segmentGrid

###### public float[] m_angleBuffer

###### public [MaterialPropertyBlock](http://docs.unity3d.com/ScriptReference/MaterialPropertyBlock.html) m_materialBlock

###### public int ID_LeftMatrix

###### public int ID_RightMatrix

###### public int ID_LeftMatrixB

###### public int ID_RightMatrixB

###### public int ID_MeshScale

###### public int ID_ObjectIndex

###### public int ID_CenterPos

###### public int ID_SideScale

###### public int ID_Color

###### public int ID_SurfaceTexA

###### public int ID_SurfaceTexB

###### public int ID_SurfaceMapping

###### public int ID_MainTex

###### public int ID_XYSMap

###### public int ID_APRMap

###### public int[] ID_LeftMatrices

###### public int[] ID_RightMatrices

###### public int[] ID_LeftMatricesB

###### public int[] ID_RightMatricesB

###### public int[] ID_MeshScales

###### public int[] ID_ObjectIndices

###### public int[] ID_CenterPositions

###### public int[] ID_SideScales

###### public int[] ID_MeshLocations

###### public [NetNodeInstanceGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNodeInstanceGuide) m_outsideNodeNotConnected

###### public [NetNodeInstanceGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNodeInstanceGuide) m_transportNodeNotConnected

###### public [NetSegmentInstanceGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegmentInstanceGuide) m_shortRoadTraffic

###### public [ServiceTypeGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/ServiceTypeGuide) m_optionsNotUsed

###### public [ServiceTypeGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/ServiceTypeGuide) m_elevationNotUsed

###### public [ServiceTypeGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/ServiceTypeGuide) m_manualUpgrade

###### public [GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) m_upgradeExistingRoad

###### public [GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) m_roadsNotUsed

###### public [GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) m_onewayRoadPlacement

###### public [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<ushort\> m_tempNodeBuffer

###### public [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<ushort\> m_tempSegmentBuffer

###### public [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_lodRgbAtlas

###### public [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_lodXysAtlas

###### public [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_lodAprAtlas

###### private [FastList`1[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1) m_serviceSegments

###### private int m_roadLayer

###### private int m_colorUpdateMinSegment

###### private int m_colorUpdateMaxSegment

###### private int m_colorUpdateMinNode

###### private int m_colorUpdateMaxNode

###### private object m_colorUpdateLock

###### private int[] m_tileNodesCount

###### public const int MAX_NODE_COUNT = 32768

###### public const int MAX_SEGMENT_COUNT = 32768

###### public const int MAX_LANE_COUNT = 262144

###### public const int MAX_MAP_NODES = 16384

###### public const int MAX_MAP_SEGMENTS = 16384

###### public const int MAX_MAP_LANES = 131072

###### public const int MAX_ASSET_NODES = 1024

###### public const int MAX_ASSET_SEGMENTS = 1024

###### public const int MAX_ASSET_LANES = 8192

###### public const float NODEGRID_CELL_SIZE = 64

###### public const int NODEGRID_RESOLUTION = 270

## Methods
###### protected void Awake()

###### private void OnDestroy()

###### public void InitializeProperties([NetProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetProperties) properties)

###### public void DestroyProperties([NetProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetProperties) properties)

###### protected void BeginRenderingImpl([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void EndRenderingImpl([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void InitRenderData()

###### private IEnumerator InitRenderDataImpl()

###### public bool UpdateColorMap([Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) colorMap)

###### public float SampleSmoothHeight([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos)

###### private void OnDrawGizmosSelected()

###### public bool CheckLimits()

###### public bool CreateNode(out ushort node, ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) randomizer, [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, uint buildIndex)

###### public void MoveNode(ushort node, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position)

###### private void MoveNode(ushort node, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position)

###### private void InitializeNode(ushort node, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### private void FinalizeNode(ushort node, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### private void ReleaseNodeSegment(ushort node, ref ushort nodeSegment)

###### public void ReleaseNode(ushort node)

###### private void PreReleaseNodeImplementation(ushort node, bool checkDeleted, bool checkTouchable)

###### private void PreReleaseNodeImplementation(ushort node, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data, bool checkDeleted, bool checkTouchable)

###### private void ReleaseNodeImplementation(ushort node)

###### private void ReleaseNodeImplementation(ushort node, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data)

###### private void UpdateSegment(ushort segment, ushort fromNode, int level)

###### public void UpdateSegment(ushort segment)

###### public void UpdateSegmentFlags(ushort segment)

###### public void UpdateSegmentRenderer(ushort segment, bool updateGroup)

###### public void UpdateNode(ushort node, ushort fromSegment, int level)

###### public void UpdateNode(ushort node)

###### public void UpdateNodeFlags(ushort node)

###### public void UpdateNodeRenderer(ushort node, bool updateGroup)

###### public bool CreateSegment(out ushort segment, ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) randomizer, [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) info, ushort startNode, ushort endNode, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startDirection, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endDirection, uint buildIndex, uint modifiedIndex, bool invert)

###### private void InitializeSegment(ushort segment, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data)

###### private void FinalizeSegment(ushort segment, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data)

###### private void ReleaseSegmentNode(ushort segment, ref ushort segmentNode, bool keepNodes)

###### private void ReleaseSegmentBlock(ushort segment, ref ushort segmentBlock)

###### public void ReleaseSegment(ushort segment, bool keepNodes)

###### private void PreReleaseSegmentImplementation(ushort segment)

###### private void PreReleaseSegmentImplementation(ushort segment, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data, bool keepNodes)

###### private void ReleaseSegmentImplementation(ushort segment)

###### private void ReleaseSegmentImplementation(ushort segment, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data, bool keepNodes)

###### public bool CreateLanes(out uint firstLane, ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) randomizer, ushort segment, int count)

###### public void ReleaseLanes(uint firstLane)

###### private void ReleaseLaneImplementation(uint lane, ref [NetLane](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetLane) data)

###### public void TerrainUpdated([TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) heightArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) surfaceArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) zoneArea)

###### public void AfterTerrainUpdate([TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) heightArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) surfaceArea, [TerrainArea](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainArea) zoneArea)

###### public void GetClosestSegments([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, ushort[] segments, out int count)

###### public bool OverlapQuad([Quad2](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Quad2) quad, float minY, float maxY, [Layer](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Layer) layers, ushort ignoreNode1, ushort ignoreNode2, ushort ignoreSegment)

###### public bool OverlapQuad([Quad2](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Quad2) quad, float minY, float maxY, [Layer](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Layer) layers, ushort ignoreNode1, ushort ignoreNode2, ushort ignoreSegment, ulong[] segmentMask)

###### public bool RayCast([Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) ray, float snapElevation, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service2, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService2, [Layer](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Layer) itemLayers, [Layer](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Layer) itemLayers2, [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode.Flags) ignoreNodeFlags, [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment.Flags) ignoreSegmentFlags, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) hit, out ushort nodeIndex, out ushort segmentIndex)

###### public void UpdateNotifications(ushort node, [Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) oldProblems, [Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) newProblems)

###### public void AddTileNode([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService)

###### public int GetTileNodeCount(int x, int z, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService)

###### public void AddServiceSegment(ushort segment, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService)

###### public void RemoveServiceSegment(ushort segment, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService)

###### public [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<ushort\> GetServiceSegments([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService)

###### protected void SimulationStepImpl(int subStep)

###### public void CheckAllMilestones()

###### public bool CalculateGroupData(int groupX, int groupZ, int layer, ref int vertexCount, ref int triangleCount, ref int objectCount, ref [VertexArrays](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.VertexArrays) vertexArrays)

###### public void PopulateGroupData(int groupX, int groupZ, int layer, ref int vertexIndex, ref int triangleIndex, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) groupPosition, [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) data, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max, ref float maxRenderDistance, ref float maxInstanceDistance, ref bool requireSurfaceMaps)

###### public void UpdateData([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### public void GetData([FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)\> data)

###### public void UpdateSegmentColors(ushort segment)

###### public void UpdateSegmentColors(ushort min, ushort max)

###### public void UpdateSegmentColors()

###### public void UpdateNodeColors(ushort node)

###### public void UpdateNodeColors(ushort min, ushort max)

###### public void UpdateNodeColors()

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

