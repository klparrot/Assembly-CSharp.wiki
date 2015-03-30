# public struct [VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked)
**Base Class**: ValueType  

## Fields
###### public [Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) m_rotation

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_position

###### public float m_travelDistance

###### public uint m_ownerCitizen

###### public ushort m_flags

###### public ushort m_nextGridParked

###### public ushort m_infoIndex

## Properties
###### public [VehicleInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo) Info { get; set; }

## Methods
###### public bool RenderInstance([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ushort parkedVehicleID)

###### public void RenderOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ushort vehicleID, [Color](http://docs.unity3d.com/ScriptReference/Color.html) color)

###### public void CheckOverlayAlpha(ref float alpha)

###### public bool RayCast(ushort vehicleID, [Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) ray, [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked.Flags) ignoreFlags, out float t)

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) GetClosestDoorPosition([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [DoorType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.DoorType) type)

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) GetRandomDoorPosition(ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) r, [DoorType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.DoorType) type)

