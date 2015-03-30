# [GameAreaManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/GameAreaManager)
**Base Class**: SimulationManagerBase<[GameAreaManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/GameAreaManager), [GameAreaProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/GameAreaProperties)>  
**Implements**: [IRenderableManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IRenderableManager)  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### public int m_areaCount

###### public int m_maxAreaCount

###### public int[] m_areaGrid

###### private [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_borderMesh

###### private [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_areaTex

###### private [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_borderMaterial

###### private [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_areaMaterial

###### private [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_decorationMaterial

###### private int ID_Color

###### private int ID_AreaMapping

###### private int ID_DecorationArea

###### private int ID_DecorationAlpha

###### private bool m_bordersVisible

###### private bool m_areasVisible

###### private bool m_areasUpdated

###### private bool m_unlocking

###### private int m_highlightAreaIndex

###### private [CameraController](https://github.com/cities-skylines/Assembly-CSharp/wiki/CameraController) m_cameraController

###### private float m_borderAlpha

###### private float m_areaAlpha

###### private int m_startTile

###### private float m_buildableArea0

###### private float m_buildableArea1

###### private float m_buildableArea2

###### private float m_buildableArea3

###### public [GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) m_areaNotUnlocked

###### public [AreasWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/AreasWrapper) m_AreasWrapper

###### private static System.Action <>f__am$cache1B

###### public const float AREAGRID_CELL_SIZE = 1920

###### public const int AREAGRID_RESOLUTION = 5

###### public const int TOTAL_AREA_RESOLUTION = 9

###### public const int AREA_MAP_RESOLUTION = 8

###### public const int DEFAULT_START_X = 2

###### public const int DEFAULT_START_Z = 2

## Properties
###### public int MaxAreaCount { get; }

###### public bool BordersVisible { get; set; }

###### public bool AreasVisible { get; set; }

###### public int HighlightAreaIndex { get; set; }

## Methods
###### protected void Awake()

###### private void OnDestroy()

###### private void CreateRelay()

###### private void ReleaseRelay()

###### public void InitializeProperties([GameAreaProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/GameAreaProperties) properties)

###### public void DestroyProperties([GameAreaProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/GameAreaProperties) properties)

###### private void OnLevelLoaded([SimulationManager.UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### private void UpdateAreaMapping()

###### private void UpdateAreaTexture()

###### protected void BeginRenderingImpl([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### private void Update()

###### protected void BeginOverlayImpl([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### private void GenerateBorderMesh()

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) GetAreaPositionSmooth(int x, int z)

###### protected void SimulationStepImpl(int subStep)

###### public void UpdateData([SimulationManager.UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### private float CalculateBuildableArea(int tileX, int tileZ)

###### public void GetData(FastList<[ColossalFramework.IO.IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)> data)

###### public bool UnlockArea(int index)

###### public bool ClampPoint(ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position)

###### public bool QuadOutOfArea([ColossalFramework.Math.Quad2](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Quad2) quad)

###### public bool PointOutOfArea([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) p)

###### public int GetAreaIndex([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) p)

###### public int GetArea(int x, int z)

###### public bool IsUnlocked(int x, int z)

###### public void GetStartTile(out int x, out int z)

###### public void SetStartTile(int x, int z)

###### public void SetStartTile(int tile)

###### public void GetTileXZ(int tile, out int x, out int z)

###### public int GetTileIndex(int x, int z)

###### public bool CanUnlock(int x, int z)

###### public int CalculateTilePrice(int tile)

###### public int CalculateTilePrice(uint ore, uint oil, uint forest, uint fertility, uint water, bool road, bool train, bool ship, bool plane, float landFlatness)

###### public int ScalePopulationTarget(int originalTarget)

###### private [UnityEngine.Bounds](http://docs.unity3d.com/ScriptReference/Bounds.html) GetFreeBounds()

###### private static void <UnlockArea>m__13B()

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

