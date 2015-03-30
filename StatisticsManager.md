# [StatisticsManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/StatisticsManager)
**Base Class**: SimulationManagerBase<[StatisticsManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/StatisticsManager), [StatisticsProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/StatisticsProperties)>  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### private uint m_startFrame

###### private [StatisticBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/StatisticBase) m_statistics

## Methods
###### protected void Awake()

###### public [StatisticBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/StatisticBase) Acquire([StatisticType](https://github.com/cities-skylines/Assembly-CSharp/wiki/StatisticType) type)

###### public [StatisticBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/StatisticBase) Acquire([StatisticType](https://github.com/cities-skylines/Assembly-CSharp/wiki/StatisticType) type, int count)

###### public void ResetAll()

###### protected void SimulationStepImpl(int subStep)

###### public void UpdateData([SimulationManager.UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### public void GetData(FastList<[ColossalFramework.IO.IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)> data)

###### public [StatisticBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/StatisticBase) Get([StatisticType](https://github.com/cities-skylines/Assembly-CSharp/wiki/StatisticType) type)

###### string ISimulationManager.GetName()

###### [ThreadProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadProfiler) ISimulationManager.GetSimulationProfiler()

###### void ISimulationManager.SimulationStep(int subStep)

