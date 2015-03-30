# [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle)
**Base Class**: System.ValueType  

## Fields
###### public [Vehicle.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) m_frame0

###### public [Vehicle.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) m_frame1

###### public [Vehicle.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) m_frame2

###### public [Vehicle.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) m_frame3

###### public [ColossalFramework.Math.Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) m_segment

###### public [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) m_targetPos0

###### public [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) m_targetPos1

###### public [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) m_targetPos2

###### public [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) m_targetPos3

###### public [Vehicle.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Flags) m_flags

###### public uint m_citizenUnits

###### public uint m_path

###### public ushort m_sourceBuilding

###### public ushort m_targetBuilding

###### public ushort m_nextGridVehicle

###### public ushort m_nextOwnVehicle

###### public ushort m_nextGuestVehicle

###### public ushort m_nextLineVehicle

###### public ushort m_transferSize

###### public ushort m_transportLine

###### public ushort m_leadingVehicle

###### public ushort m_trailingVehicle

###### public ushort m_cargoParent

###### public ushort m_firstCargo

###### public ushort m_nextCargo

###### public ushort m_infoIndex

###### public byte m_transferType

###### public byte m_waitCounter

###### public byte m_blockCounter

###### public byte m_lastFrame

###### public byte m_pathPositionIndex

###### public byte m_lastPathOffset

###### public byte m_gateIndex

## Properties
###### public [VehicleInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo) Info { get; set; }

## Methods
###### public bool RenderInstance([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ushort vehicleID)

###### public static void RenderInstance([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [VehicleInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo) info, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [UnityEngine.Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) rotation, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) swayPosition, [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) lightState, [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) tyrePosition, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, float acceleration, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color, [Vehicle.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Flags) flags, [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id)

###### public void RenderOverlay([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ushort vehicleID, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color)

###### public void CheckOverlayAlpha(ref float alpha)

###### public static void RenderLod([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [VehicleInfoBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfoBase) info)

###### public void PlayAudio([AudioManager.ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo, ushort vehicleID)

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) GetSmoothPosition(ushort vehicleID)

###### public void GetSmoothPosition(ushort vehicleID, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, out [UnityEngine.Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) rotation)

###### public [Vehicle.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) GetLastFrameData()

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) GetLastFramePosition()

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) GetLastFrameVelocity()

###### public [Vehicle.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) GetFrameData(uint simulationFrame)

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) GetFramePosition(uint simulationFrame)

###### public void SetFrameData(uint simulationFrame, [Vehicle.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) data)

###### public [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) GetTargetPos(int index)

###### public void SetTargetPos(int index, [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) pos)

###### public bool RayCast(ushort vehicleID, [ColossalFramework.Math.Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) ray, [Vehicle.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Flags) ignoreFlags, out float t)

###### public ushort GetFirstVehicle(ushort vehicleID)

###### public ushort GetLastVehicle(ushort vehicleID)

###### public float CalculateTotalLength(ushort vehicleID)

###### public void Spawn(ushort vehicleID)

###### public void Unspawn(ushort vehicleID)

###### public static bool GetClosestFreeTrailer(ushort vehicleID, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, out ushort trailerID, out uint unitID)

###### public uint GetNotFullCitizenUnit([CitizenUnit.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenUnit.Flags) flag)

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) GetClosestDoorPosition([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [VehicleInfo.DoorType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.DoorType) type)

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) GetRandomDoorPosition(ref [ColossalFramework.Math.Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) r, [VehicleInfo.DoorType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.DoorType) type)

