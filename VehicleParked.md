# [VehicleParked](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked)
**Base Class**: System.ValueType  

## Fields
###### public [UnityEngine.Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) m_rotation

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_position

###### public float m_travelDistance

###### public uint m_ownerCitizen

###### public ushort m_flags

###### public ushort m_nextGridParked

###### public ushort m_infoIndex

## Properties
###### public [VehicleInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo) Info { get; set; }

## Methods
###### public bool RenderInstance([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ushort parkedVehicleID)

###### public void RenderOverlay([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ushort vehicleID, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color)

###### public void CheckOverlayAlpha(ref float alpha)

###### public bool RayCast(ushort vehicleID, [ColossalFramework.Math.Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) ray, [VehicleParked.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleParked.Flags) ignoreFlags, out float t)

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) GetClosestDoorPosition([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [VehicleInfo.DoorType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.DoorType) type)

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) GetRandomDoorPosition(ref [ColossalFramework.Math.Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) r, [VehicleInfo.DoorType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.DoorType) type)

