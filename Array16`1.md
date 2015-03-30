# public class [Array16\<T\>](https://github.com/cities-skylines/Assembly-CSharp/wiki/Array16`1)

## Fields
###### public uint m_size

###### public T[] m_buffer

###### private uint m_unusedCount

###### private ushort[] m_unusedItems

## Constructors
###### public Array16`1(uint arraySize)

## Methods
###### public bool CreateItem(out ushort item)

###### public bool CreateItem(out ushort item, ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) r)

###### public ushort NextFreeItem()

###### public ushort NextFreeItem(ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) r)

###### public void ReleaseItem(ushort item)

###### public void ClearUnused()

###### public uint ItemCount()

