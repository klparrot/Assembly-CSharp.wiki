# public class [NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo)

This class represents segments in the transport network of Cities Skylines. E.g. roads, rail, power lines, bus lines, water pipes.

**Base Class**: [PrefabInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabInfo)  

## Fields
###### public [CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_placementCursor

###### public [CursorInfo](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.CursorInfo) m_upgradeCursor

###### public [ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) m_class

###### public [MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) m_UnlockMilestone

###### public [Placement](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Placement) m_placementStyle

###### public [Availability](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Availability) m_availableIn

###### public [ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) m_connectionClass

###### public [ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) m_intersectClass

###### public float m_halfWidth

###### public float m_pavementWidth

###### public float m_segmentLength

###### public float m_minHeight

###### public float m_maxHeight

###### public float m_maxSlope

###### public float m_maxBuildAngle

###### public float m_maxTurnAngle

###### public float m_minCornerOffset

###### public float m_buildHeight

###### public float m_surfaceLevel

###### public bool m_createPavement

###### public bool m_createGravel

###### public bool m_createRuining

###### public bool m_flattenTerrain

###### public bool m_lowerTerrain

###### public bool m_clipTerrain

###### public bool m_followTerrain

###### public bool m_flatJunctions

###### public bool m_clipSegmentEnds

###### public bool m_twistSegmentEnds

###### public bool m_straightSegmentEnds

###### public bool m_enableBendingSegments

###### public bool m_enableBendingNodes

###### public bool m_enableMiddleNodes

###### public bool m_requireContinuous

###### public bool m_canCrossLanes

###### public bool m_canCollide

###### public bool m_blockWater

###### public bool m_autoRemove

###### public bool m_overlayVisible

###### public bool m_useFixedHeight

###### public bool m_snapBuildingNodes

###### public bool m_canDisable

###### public [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Flags) m_setVehicleFlags

###### public [Lane[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Lane) m_lanes

###### public [Segment[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Segment) m_segments

###### public [Node[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Node) m_nodes

###### public int[] m_sortedLanes

###### public bool m_requireSurfaceMaps

###### public bool m_requireSegmentRenderers

###### public bool m_requireDirectRenderers

###### public float m_maxBuildAngleCos

###### public float m_maxTurnAngleCos

###### public [NetAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetAI) m_netAI

###### public bool m_hasForwardVehicleLanes

###### public bool m_hasBackwardVehicleLanes

###### public float m_averageVehicleLaneSpeed

###### public [NetTypeGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetTypeGuide) m_notUsedGuide

###### public bool m_hasParkingSpaces

###### public int m_treeLayers

###### public int m_netLayers

###### public float m_maxPropDistance

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) m_color

###### private static [MaterialPropertyBlock](http://docs.unity3d.com/ScriptReference/MaterialPropertyBlock.html) m_materialPropertyBlock

###### private static [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_propDecalSceneMaterial

## Methods
###### public static [Direction](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Direction) InvertDirection([Direction](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Direction) direction)

###### public float GetMinNodeDistance()

###### public [ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) GetConnectionClass()

###### public bool IsCombatible([NetInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo) with)

###### public void InitializePrefab()

###### public void DestroyPrefab()

###### public void RefreshLevelOfDetail()

###### public void CheckReferences()

###### private void OnDrawGizmosSelected()

###### protected void LateUpdate()

###### private bool InitSegmentInfo([Segment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Segment) info, ref bool requireSurfaceMaps)

###### private static void DestroySegmentInfo([Segment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Segment) info)

###### private bool InitNodeInfo([Node](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Node) info, ref bool requireSurfaceMaps, ref bool requireSegmentRenderers, ref bool requireDirectRenderers)

###### private static void DestroyNodeInfo([Node](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Node) info)

###### public static void InitMeshData([Segment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Segment) info, [Rect](http://docs.unity3d.com/ScriptReference/Rect.html) atlasRect, [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) rgbAtlas, [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) xysAtlas, [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) aprAtlas)

###### public static void InitMeshData([Node](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetInfo.Node) info, [Rect](http://docs.unity3d.com/ScriptReference/Rect.html) atlasRect, [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) rgbAtlas, [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) xysAtlas, [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) aprAtlas)

###### private static [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) GenerateCombinedLodMesh([Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) srcMesh, [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) destMesh, [Rect](http://docs.unity3d.com/ScriptReference/Rect.html) atlasRect, bool preserveUVs, bool generateTangents)

###### public string GetLocalizedTitle()

###### public string GetUncheckedLocalizedTitle()

###### public string GetLocalizedDescription()

###### public string GetLocalizedDescriptionShort()

###### public [PrefabAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabAI) GetAI()

###### public [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) GetService()

###### public [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) GetSubService()

###### public [MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) GetUnlockMilestone()

###### public int GetConstructionCost()

###### public int GetMaintenanceCost()

