# [DistrictManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictManager)
**Base Class**: SimulationManagerBase<[DistrictManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictManager), [DistrictProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictProperties)>  
**Implements**: [IRenderableManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IRenderableManager)  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### public int m_districtCount

###### public Array8<[District](https://github.com/cities-skylines/Assembly-CSharp/wiki/District)> m_districts

###### public DistrictManager.Cell[] m_districtGrid

###### public uint m_nextPolicyMessageFrame1

###### public uint m_nextPolicyMessageFrame2

###### public [GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) m_districtsNotUsed

###### public [GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) m_policiesNotUsed

###### private int m_modifiedX1

###### private int m_modifiedZ1

###### private int m_modifiedX2

###### private int m_modifiedZ2

###### private bool m_fullUpdate

###### private bool m_districtsVisible

###### private bool m_namesVisible

###### private bool m_districtsInfoVisible

###### private bool m_namesModified

###### private int m_highlightDistrict

###### private object m_modifyLock

###### private [DistrictPolicies.Policies](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Policies) m_highlightPolicy

###### private [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_districtTexture1

###### private [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_districtTexture2

###### private [UnityEngine.Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) m_colorBuffer

###### private ushort[] m_distanceBuffer

###### private ushort[] m_indexBuffer

###### private DistrictManager.TempDistrictData[] m_tempData

###### private [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_nameMesh

###### private [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_iconMesh

###### private [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_nameMaterial

###### private [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_iconMaterial

###### private [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_areaMaterial

###### private int ID_Districts1

###### private int ID_Districts2

###### private int ID_DistrictMapping

###### private int ID_Highlight1

###### private int ID_Highlight2

###### private uint m_districtPoliciesSet

###### private static string[] kCategories

###### private static System.Action <>f__am$cache25

###### private static System.Action <>f__am$cache26

###### private static System.Action <>f__am$cache27

###### public const float DISTRICTGRID_CELL_SIZE = 19,2

###### public const int DISTRICTGRID_RESOLUTION = 512

###### public const int MAX_DISTRICT_COUNT = 128

## Properties
###### public bool DistrictsVisible { get; set; }

###### public bool NamesVisible { get; set; }

###### public bool DistrictsInfoVisible { get; set; }

###### public int HighlightDistrict { get; set; }

###### public [DistrictPolicies.Policies](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Policies) HighlightPolicy { get; set; }

## Methods
###### private void RequestCharacterInfo()

###### protected void Awake()

###### private void OnDestroy()

###### public void InitializeProperties([DistrictProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictProperties) properties)

###### public void DestroyProperties([DistrictProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictProperties) properties)

###### private void UpdateNamesCallback([UnityEngine.Font](http://docs.unity3d.com/ScriptReference/Font.html) font)

###### private void UpdateNames()

###### protected void EndRenderingImpl([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void RenderHighlight([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, byte district, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color)

###### public void CheckOverlayAlpha([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, byte district, ref float alpha)

###### protected void BeginOverlayImpl([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void EndOverlayImpl([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### private void UpdateTexture()

###### private void AddDistrictColor1(byte district, byte alpha, ref [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) color1)

###### private void AddDistrictColor2(byte district, [DistrictPolicies.Policies](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Policies) policy, byte alpha, bool inArea, ref [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) color2)

###### public bool CheckLimits()

###### public System.Collections.Generic.IEnumerator<bool> SetDistrictName(int district, string name)

###### public void AreaModified(int minX, int minZ, int maxX, int maxZ, bool fullUpdate)

###### public bool RayCast([ColossalFramework.Math.Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) ray, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) rayRight, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) hit, out byte district)

###### public void NamesModified()

###### public bool IsCityPolicySet([DistrictPolicies.Policies](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Policies) policy)

###### public void SetCityPolicy([DistrictPolicies.Policies](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Policies) policy)

###### public void UnsetCityPolicy([DistrictPolicies.Policies](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Policies) policy)

###### public bool IsDistrictPolicySet([DistrictPolicies.Policies](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Policies) policy, byte district)

###### public void SetDistrictPolicy([DistrictPolicies.Policies](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Policies) policy, byte district)

###### public void UnsetDistrictPolicy([DistrictPolicies.Policies](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Policies) policy, byte district)

###### public void GetDistrictArea(byte district, out int minX, out int minZ, out int maxX, out int maxZ)

###### public bool CreateDistrict(out byte district)

###### private void CheckUniquePolicies()

###### public void ReleaseDistrict(byte district)

###### public byte GetDistrict(int x, int z)

###### public byte GetDistrict([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos)

###### public byte SampleDistrict([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos)

###### private void SetBitAlphas([DistrictManager.Cell](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictManager.Cell) cell, int alpha, ref int b1, ref int b2, ref int b3, ref int b4, ref int b5, ref int b6, ref int b7)

###### private void SetBitAlphas(int district, int alpha, ref int b1, ref int b2, ref int b3, ref int b4, ref int b5, ref int b6, ref int b7)

###### public void ModifyCell(int x, int z, [DistrictManager.Cell](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictManager.Cell) cell)

###### private void Exchange(ref byte alpha1, ref byte alpha2, ref byte district1, ref byte district2)

###### private void EraseDistrict(byte district, ref [District](https://github.com/cities-skylines/Assembly-CSharp/wiki/District) data, uint amount)

###### private void ReleaseDistrictImplementation(byte district, ref [District](https://github.com/cities-skylines/Assembly-CSharp/wiki/District) data)

###### protected void SimulationStepImpl(int subStep)

###### public void UpdateData([SimulationManager.UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### public void GetData(FastList<[ColossalFramework.IO.IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)> data)

###### public string GetDistrictName(int district)

###### private string GenerateName(int district)

###### private static void <SetDistrictPolicy>m__A()

###### private static void <CreateDistrict>m__B()

###### private static void <CheckUniquePolicies>m__C()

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

