# [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID)
**Base Class**: System.ValueType  
**Implements**: System.IEquatable<[InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID)>  

## Fields
###### private uint m_id

###### public static [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) Empty

###### private const uint OBJECT_TYPE = 4278190080

###### private const uint OBJECT_INDEX = 16777215

###### private const uint OBJECT_BUILDING = 16777216

###### private const uint OBJECT_VEHICLE = 33554432

###### private const uint OBJECT_DISTRICT = 50331648

###### private const uint OBJECT_CITIZEN = 67108864

###### private const uint OBJECT_NETNODE = 83886080

###### private const uint OBJECT_NETSEGMENT = 100663296

###### private const uint OBJECT_PARKEDVEHICLE = 117440512

###### private const uint OBJECT_TRANSPORT = 134217728

###### private const uint OBJECT_CITIZENINSTANCE = 150994944

###### private const uint OBJECT_PROP = 167772160

###### private const uint OBJECT_TREE = 184549376

## Properties
###### public bool IsEmpty { get; }

###### public [InstanceType](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceType) Type { get; set; }

###### public uint RawData { get; set; }

###### public uint Index { get; set; }

###### public ushort Building { get; set; }

###### public ushort Vehicle { get; set; }

###### public byte District { get; set; }

###### public uint Citizen { get; set; }

###### public ushort NetNode { get; set; }

###### public ushort NetSegment { get; set; }

###### public ushort ParkedVehicle { get; set; }

###### public ushort TransportLine { get; set; }

###### public ushort CitizenInstance { get; set; }

###### public ushort Prop { get; set; }

###### public uint Tree { get; set; }

## Methods
###### public bool Equals(object obj)

###### public bool Equals([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) obj)

###### public int GetHashCode()

###### public string ToString()

###### public void Serialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public void Deserialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public static bool op_Equality([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) x, [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) y)

###### public static bool op_Inequality([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) x, [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) y)

###### public static bool op_LessThanOrEqual([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) x, [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) y)

###### public static bool op_GreaterThanOrEqual([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) x, [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) y)

###### public static bool op_LessThan([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) x, [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) y)

###### public static bool op_GreaterThan([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) x, [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) y)

