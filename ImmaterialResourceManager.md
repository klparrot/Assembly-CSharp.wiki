# [ImmaterialResourceManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager)
**Base Class**: SimulationManagerBase<[ImmaterialResourceManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager), [ImmaterialResourceProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceProperties)>  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### private ushort[] m_localFinalResources

###### private ushort[] m_localTempResources

###### private [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) m_resourceTexture

###### private int[] m_globalFinalResources

###### private int[] m_globalTempResources

###### private int[] m_totalFinalResources

###### private int[] m_totalTempResources

###### private int[] m_totalTempResourcesMul

###### private int[] m_modifiedX1

###### private int[] m_modifiedX2

###### private bool m_modified

###### private [ImmaterialResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) m_resourceMapVisible

###### public const float RESOURCEGRID_CELL_SIZE = 38,4

###### public const int RESOURCEGRID_RESOLUTION = 256

###### public const int RESOURCE_COUNT = 20

## Properties
###### public [ImmaterialResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) ResourceMapVisible { get; set; }

## Methods
###### protected void Awake()

###### private void OnDestroy()

###### private void UpdateResourceMapping()

###### private void LateUpdate()

###### private void UpdateTexture()

###### private void AddLocalResource(int x, int z, int multiplier, ref int amount)

###### public void AreaModified(int minX, int minZ, int maxX, int maxZ)

###### private void AddResource(ref ushort buffer, int rate)

###### private void AddResource(ref int buffer, int rate)

###### public int AddResource([ImmaterialResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resource, int rate, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float radius)

###### public int AddResource([ImmaterialResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resource, int rate)

###### public static int CalculateResourceEffect(int resourceRate, int middleRate, int maxRate, int middleEffect, int maxEffect)

###### private static bool CalculateLocalResources(int x, int z, ushort[] buffer, int[] global, ushort[] target, int index)

###### private static void CalculateTotalResources(int[] buffer, int[] bufferMul, int[] target)

###### public void CheckResource([ImmaterialResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resource, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, out int local, out int total)

###### public void CheckLocalResource([ImmaterialResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resource, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, out int local)

###### public void CheckLocalResources([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, out ushort[] resources, out int index)

###### public void CheckTotalResource([ImmaterialResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resource, out int total)

###### protected void SimulationStepImpl(int subStep)

###### public void GetData(FastList<[ColossalFramework.IO.IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)> data)

###### string ISimulationManager.GetName()

###### [ThreadProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadProfiler) ISimulationManager.GetSimulationProfiler()

###### void ISimulationManager.SimulationStep(int subStep)

