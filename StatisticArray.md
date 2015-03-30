# [StatisticArray](https://github.com/cities-skylines/Assembly-CSharp/wiki/StatisticArray)
**Base Class**: [StatisticBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/StatisticBase)  
**Implements**: [ColossalFramework.IO.IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)  

## Fields
###### private StatisticBase[] m_array

## Methods
###### public void Reset()

###### public [StatisticBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/StatisticBase) Acquire(int index, int count)

###### public void Add(int delta)

###### public void Set(int value)

###### public void Add(long delta)

###### public void Set(long value)

###### public void Add(float delta)

###### public void Set(float value)

###### public void Tick()

###### public void Serialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public void Deserialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public void AfterDeserialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public [StatisticBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/StatisticBase) Get(int index)

###### public int GetLatestInt32()

###### public int GetTotalInt32()

###### public long GetLatestInt64()

###### public long GetTotalInt64()

###### public float GetLatestFloat()

###### public float GetTotalFloat()

###### public void GetValues(double[] buffer, out int count, out System.DateTime startTime, out System.DateTime endTime)

###### public void AddValues(double[] buffer, ref int count, ref System.DateTime startTime, ref System.DateTime endTime)

