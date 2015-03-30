# [TransferManager.TransferOffer](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransferManager.TransferOffer)
**Base Class**: System.ValueType  

## Fields
###### public uint m_flags

###### public [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) m_object

###### public const uint FLAG_ACTIVE = 1

###### public const uint FLAG_LARGE_POS = 2

###### public const uint FLAG_PRIORITY = 240

###### public const uint FLAG_AMOUNT = 65280

###### public const uint FLAG_POSITION_X = 16711680

###### public const uint FLAG_POSITION_Z = 4278190080

###### public const uint OBJECT_BUILDING = 16777216

###### public const uint OBJECT_VEHICLE = 33554432

###### public const uint OBJECT_CITIZEN = 67108864

###### public const uint OBJECT_TRANSPORT = 134217728

###### public const uint OBJECT_TYPE = 4278190080

###### public const uint OBJECT_INDEX = 16777215

## Properties
###### public bool Active { get; set; }

###### public int Priority { get; set; }

###### public int Amount { get; set; }

###### public int PositionX { get; set; }

###### public int PositionZ { get; set; }

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) Position { get; set; }

###### public ushort Building { get; set; }

###### public ushort Vehicle { get; set; }

###### public uint Citizen { get; set; }

###### public ushort TransportLine { get; set; }

