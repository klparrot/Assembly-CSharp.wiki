# public struct [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle)
**Base Class**: ValueType  

## Fields
###### public [Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) m_frame0

###### public [Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) m_frame1

###### public [Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) m_frame2

###### public [Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) m_frame3

###### public [Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) m_segment

###### public Vector4 m_targetPos0

###### public Vector4 m_targetPos1

###### public Vector4 m_targetPos2

###### public Vector4 m_targetPos3

###### public [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Flags) m_flags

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
###### public bool RenderInstance([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ushort vehicleID)

###### public static void RenderInstance([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [VehicleInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo) info, Vector3 position, Quaternion rotation, Vector3 swayPosition, Vector4 lightState, Vector4 tyrePosition, Vector3 velocity, float acceleration, Color color, [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Flags) flags, [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id)

###### public void RenderOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ushort vehicleID, Color color)

###### public void CheckOverlayAlpha(ref float alpha)

###### public static void RenderLod([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [VehicleInfoBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfoBase) info)

###### public void PlayAudio([ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo, ushort vehicleID)

###### public Vector3 GetSmoothPosition(ushort vehicleID)

###### public void GetSmoothPosition(ushort vehicleID, out Vector3 position, out Quaternion rotation)

###### public [Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) GetLastFrameData()

###### public Vector3 GetLastFramePosition()

###### public Vector3 GetLastFrameVelocity()

###### public [Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) GetFrameData(uint simulationFrame)

###### public Vector3 GetFramePosition(uint simulationFrame)

###### public void SetFrameData(uint simulationFrame, [Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Frame) data)

###### public Vector4 GetTargetPos(int index)

###### public void SetTargetPos(int index, Vector4 pos)

###### public bool RayCast(ushort vehicleID, [Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) ray, [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle.Flags) ignoreFlags, out float t)

###### public ushort GetFirstVehicle(ushort vehicleID)

###### public ushort GetLastVehicle(ushort vehicleID)

###### public float CalculateTotalLength(ushort vehicleID)

###### public void Spawn(ushort vehicleID)

###### public void Unspawn(ushort vehicleID)

###### public static bool GetClosestFreeTrailer(ushort vehicleID, Vector3 position, out ushort trailerID, out uint unitID)

###### public uint GetNotFullCitizenUnit([Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenUnit.Flags) flag)

###### public Vector3 GetClosestDoorPosition(Vector3 position, [DoorType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.DoorType) type)

###### public Vector3 GetRandomDoorPosition(ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) r, [DoorType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.DoorType) type)

