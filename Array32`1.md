# public class [Array32](https://github.com/cities-skylines/Assembly-CSharp/wiki/Array32`1)\<T\>

## Fields
###### public uint m_size

###### public T[] m_buffer

###### private uint m_unusedCount

###### private uint[] m_unusedItems

## Constructors
###### public Array32`1(uint arraySize)

## Methods
###### public bool CreateItem(out uint item)

###### public bool CreateItem(out uint item, ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) r)

###### public uint NextFreeItem()

###### public uint NextFreeItem(ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) r)

###### public void ReleaseItem(uint item)

###### public void ClearUnused()

###### public uint ItemCount()

