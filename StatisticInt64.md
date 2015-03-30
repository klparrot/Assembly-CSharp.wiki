# [StatisticInt64](https://github.com/cities-skylines/Assembly-CSharp/wiki/StatisticInt64)
**Base Class**: [StatisticBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/StatisticBase)  
**Implements**: [ColossalFramework.IO.IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)  

## Fields
###### private uint m_startFrame

###### private uint m_endFrame

###### private long m_temporary1

###### private long m_temporary2

###### private long m_latest

###### private long m_total

###### private long[] m_buffer

###### private uint m_count

###### private uint m_shift

###### private uint m_index

###### private const uint BUFFER_SIZE = 256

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

