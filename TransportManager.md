# public class [TransportManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportManager)
**Base Class**: [SimulationManagerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManagerBase`2)\<[TransportManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportManager), [TransportProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportProperties)\>  
**Implements**: [IRenderableManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IRenderableManager)  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### public int m_lineCount

###### public int m_infoCount

###### public [Array16](https://github.com/cities-skylines/Assembly-CSharp/wiki/Array16`1)\<[TransportLine](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportLine)\> m_lines

###### public [Mesh[]](http://docs.unity3d.com/ScriptReference/Mesh.html) m_lineMeshes

###### public [MeshData[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) m_lineMeshData

###### public LineSegment[][] m_lineSegments

###### public Bezier3[][] m_lineCurves

###### public ulong[] m_updatedLines

###### public bool m_linesUpdated

###### public int m_metroLayer

###### public [MaterialPropertyBlock](http://docs.unity3d.com/ScriptReference/MaterialPropertyBlock.html) m_materialBlock

###### public int ID_Color

###### public [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_patchMaterial

###### public [TransportPassengerData[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportPassengerData) m_passengers

###### private ushort[] m_lineNumber

###### private bool m_linesVisible

###### private [Camera](http://docs.unity3d.com/ScriptReference/Camera.html) m_undergroundCamera

###### private [TransportPatch[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportPatch) m_patches

###### private bool m_patchesDirty

###### public const int MAX_LINE_COUNT = 256

## Properties
###### public bool LinesVisible { get; set; }

## Methods
###### protected void Awake()

###### private void OnDestroy()

###### public void InitializeProperties([TransportProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportProperties) properties)

###### public void DestroyProperties([TransportProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportProperties) properties)

###### private void UpdateVisibility()

###### protected void BeginOverlayImpl([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void UndergroundOverlayImpl([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### private void RenderLines([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, int layerMask)

###### private void UpdateMesh(ushort lineID)

###### public bool CheckLimits()

###### public bool CreateLine(out ushort lineID, ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) randomizer, [TransportInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportInfo) info, bool newNumber)

###### public void ReleaseLine(ushort lineID)

###### private void ReleaseLineImplementation(ushort lineID, ref [TransportLine](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportLine) data)

###### public void SetPatchDirty(ushort segmentID, [TransportInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportInfo) info, bool canCreate)

###### public void SetPatchDirty(int x, int z, [TransportInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportInfo) info, bool canCreate)

###### public void UpdateLine(ushort lineID)

###### public bool RayCast([Ray](http://docs.unity3d.com/ScriptReference/Ray.html) ray, float rayLength, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) hit, out ushort lineIndex, out int stopIndex, out int segmentIndex)

###### protected void SimulationStepImpl(int subStep)

###### public IEnumerator\<bool\> SetLineColor(ushort lineID, [Color](http://docs.unity3d.com/ScriptReference/Color.html) color)

###### public IEnumerator\<bool\> SetLineName(ushort lineID, string name)

###### public void CheckAllMilestones()

###### public void UpdateData([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### public void GetData([FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)\> data)

###### public string GetLineName(ushort lineID)

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) GetLineColor(ushort lineID)

###### private string GenerateName(ushort lineID)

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

