# public class [Array8](https://github.com/cities-skylines/Assembly-CSharp/wiki/Array8`1)\<T\>

## Fields
###### public uint m_size

###### public T[] m_buffer

###### private uint m_unusedCount

###### private byte[] m_unusedItems

## Constructors
###### public Array8`1(uint arraySize)

## Methods
###### public bool CreateItem(out byte item)

###### public bool CreateItem(out byte item, ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) r)

###### public byte NextFreeItem()

###### public void ReleaseItem(byte item)

###### public void ClearUnused()

###### public uint ItemCount()

