# public class [StatisticsManager](https://github.com/klparrot/Assembly-CSharp/wiki/StatisticsManager)
**Base Class**: [SimulationManagerBase](https://github.com/klparrot/Assembly-CSharp/wiki/SimulationManagerBase`2)\<[StatisticsManager](https://github.com/klparrot/Assembly-CSharp/wiki/StatisticsManager), [StatisticsProperties](https://github.com/klparrot/Assembly-CSharp/wiki/StatisticsProperties)\>  
**Implements**: [ISimulationManager](https://github.com/klparrot/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### private uint m_startFrame

###### private [StatisticBase](https://github.com/klparrot/Assembly-CSharp/wiki/StatisticBase) m_statistics

## Methods
###### protected void Awake()

###### public [StatisticBase](https://github.com/klparrot/Assembly-CSharp/wiki/StatisticBase) Acquire([StatisticType](https://github.com/klparrot/Assembly-CSharp/wiki/StatisticType) type)

###### public [StatisticBase](https://github.com/klparrot/Assembly-CSharp/wiki/StatisticBase) Acquire([StatisticType](https://github.com/klparrot/Assembly-CSharp/wiki/StatisticType) type, int count)

###### public void ResetAll()

###### protected void SimulationStepImpl(int subStep)

###### public void UpdateData([UpdateMode](https://github.com/klparrot/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### public void GetData([FastList](https://github.com/klparrot/Assembly-CSharp/wiki/FastList`1)\<[IDataContainer](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)\> data)

###### public [StatisticBase](https://github.com/klparrot/Assembly-CSharp/wiki/StatisticBase) Get([StatisticType](https://github.com/klparrot/Assembly-CSharp/wiki/StatisticType) type)

###### string ISimulationManager.GetName()

###### [ThreadProfiler](https://github.com/klparrot/Assembly-CSharp/wiki/ThreadProfiler) ISimulationManager.GetSimulationProfiler()

###### void ISimulationManager.SimulationStep(int subStep)

