# [Array8<T>](https://github.com/cities-skylines/Assembly-CSharp/wiki/Array8`1)

## Fields
###### public uint m_size

###### public T[] m_buffer

###### private uint m_unusedCount

###### private byte[] m_unusedItems

## Methods
###### public bool CreateItem(out byte item)

###### public bool CreateItem(out byte item, ref [ColossalFramework.Math.Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) r)

###### public byte NextFreeItem()

###### public void ReleaseItem(byte item)

###### public void ClearUnused()

###### public uint ItemCount()

