# public class [RenderManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager)
**Base Class**: [SimulationManagerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManagerBase`2)\<[RenderManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager), [RenderProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderProperties)\>  
**Implements**: [IRenderableManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IRenderableManager)  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### public ulong[] m_updatedGroups1

###### public bool m_groupsUpdated1

###### public [Instance[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.Instance) m_instances

###### public ushort[] m_indices

###### public [RenderGroup[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup) m_groups

###### public [MegaRenderGroup[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/MegaRenderGroup) m_megaGroups

###### public [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[RenderGroup](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup)\> m_renderedGroups

###### public [Material[]](http://docs.unity3d.com/ScriptReference/Material.html) m_groupLayerMaterials

###### public bool m_outOfInstances

###### public [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_objectColorMap

###### public [Transform](http://docs.unity3d.com/ScriptReference/Transform.html) m_lightPoolRoot

###### public [LightSource](https://github.com/cities-skylines/Assembly-CSharp/wiki/LightSource) m_lightPool

###### public Dictionary\<[InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID), [LightSource](https://github.com/cities-skylines/Assembly-CSharp/wiki/LightSource)\> m_tempLights

###### public int m_lightSourcesCreated

###### public int m_freeLightSources

###### private uint m_currentFrame

###### private uint m_currentInstance

###### private int m_lastUpdatedGroup

###### private int m_requiredUpdatedGroup

###### private object m_updateLock

###### private float m_requiredAspect

###### private float m_cameraHeight

###### private [Camera](http://docs.unity3d.com/ScriptReference/Camera.html) m_mainCamera

###### private [Camera](http://docs.unity3d.com/ScriptReference/Camera.html) m_undergroundCamera

###### private [CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) m_cameraInfo

###### private [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[LightData](https://github.com/cities-skylines/Assembly-CSharp/wiki/LightData)\> m_lightEvents

###### private [OverlayEffect](https://github.com/cities-skylines/Assembly-CSharp/wiki/OverlayEffect) m_overlay

###### public static int OBJECT_COLORMAP_WIDTH

###### public static int OBJECT_COLORMAP_HEIGHT

###### public static [Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) DefaultColorLocation

###### private static [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[IRenderableManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IRenderableManager)\> m_renderables

###### private static int m_levelOfDetail

###### private static float m_levelOfDetailFactor

###### private static float m_levelOfDetailFactor2

###### public const int MAX_INSTANCE_COUNT = 4096

###### public const float GROUP_CELL_SIZE = 384

###### public const int GROUP_RESOLUTION = 45

###### public const float MEGA_GROUP_CELL_SIZE = 1920

###### public const int MEGA_GROUP_RESOLUTION = 9

###### public const int MAX_INSTANCE_HOLDERS = 98304

## Properties
###### public [OverlayEffect](https://github.com/cities-skylines/Assembly-CSharp/wiki/OverlayEffect) OverlayEffect { get; }

###### public [CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) CurrentCameraInfo { get; }

###### public float RequiredAspect { get; set; }

###### public float CameraHeight { get; set; }

###### public static int LevelOfDetail { get; set; }

###### public static float LevelOfDetailFactor { get; }

###### public static float LevelOfDetailFactor2 { get; }

## Constructors
###### static RenderManager()

## Methods
###### protected void Awake()

###### private void OnDestroy()

###### private void RefreshLevelOfDetail()

###### private void RefreshLevelOfDetail()

###### public static void RegisterRenderableManager([IRenderableManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IRenderableManager) manager)

###### public static void GetManagers(out [IRenderableManager[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/IRenderableManager) managers, out int count)

###### public void InitializeProperties([RenderProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderProperties) properties)

###### public void DestroyProperties([RenderProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderProperties) properties)

###### public void DrawLight([LightData](https://github.com/cities-skylines/Assembly-CSharp/wiki/LightData) data)

###### public void KeepLight([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id)

###### public [LightSource](https://github.com/cities-skylines/Assembly-CSharp/wiki/LightSource) ObtainLightSource()

###### public void ReleaseLightSource([LightSource](https://github.com/cities-skylines/Assembly-CSharp/wiki/LightSource) source)

###### private static [Transform](http://docs.unity3d.com/ScriptReference/Transform.html) GetLightPoolRoot()

###### private IEnumerator UpdateRenderGroup(int index)

###### private void LateUpdate()

###### public void UpdateCameraInfo()

###### protected void EndRenderingImpl([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public static void Managers_RenderOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public static void Managers_UndergroundOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public static void Managers_InitRenderData()

###### private void UpdateColorMap()

###### public bool RequireInstance(uint holder, uint count, out uint instanceIndex)

###### public void ReleaseInstance(uint holder)

###### public void UpdateMegaGroup(int x, int z, int layer)

###### private void OnDrawGizmosSelected()

###### public void AddEvent([LightData](https://github.com/cities-skylines/Assembly-CSharp/wiki/LightData) data)

###### public void UpdateInstance(uint holder)

###### public void UpdateGroup(int x, int z, int layer)

###### protected void SimulationStepImpl(int subStep)

###### public void UpdateData([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### public void LateUpdateData([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### public static bool Managers_CalculateGroupData(int groupX, int groupZ, int layer, ref int vertexCount, ref int triangleCount, ref int objectCount, ref [VertexArrays](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.VertexArrays) vertexArrays)

###### public static void Managers_PopulateGroupData(int groupX, int groupZ, int layer, ref int vertexIndex, ref int triangleIndex, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) groupPosition, [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) data, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max, ref float maxRenderDistance, ref float maxInstanceDistance, ref bool requireSurfaceMaps)

###### public static [Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) GetColorLocation(uint instanceHolder)

###### public static void GetColorLocation(uint instanceHolder, out int x, out int y)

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

