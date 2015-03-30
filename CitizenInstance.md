# [CitizenInstance](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance)
**Base Class**: System.ValueType  

## Fields
###### public [CitizenInstance.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance.Frame) m_frame0

###### public [CitizenInstance.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance.Frame) m_frame1

###### public [CitizenInstance.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance.Frame) m_frame2

###### public [CitizenInstance.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance.Frame) m_frame3

###### public [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) m_targetPos

###### public [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_targetDir

###### public [CitizenInstance.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance.Flags) m_flags

###### public uint m_citizen

###### public uint m_path

###### public ushort m_sourceBuilding

###### public ushort m_targetBuilding

###### public ushort m_nextGridInstance

###### public ushort m_nextSourceInstance

###### public ushort m_nextTargetInstance

###### public ushort m_infoIndex

###### public byte m_lastFrame

###### public byte m_pathPositionIndex

###### public byte m_lastPathOffset

###### public byte m_waitCounter

###### public byte m_targetSeed

## Properties
###### public [CitizenInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInfo) Info { get; set; }

## Methods
###### public bool RenderInstance([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ushort instanceID)

###### public static void RenderLod([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [CitizenInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInfo) info)

###### public static void RenderUndergroundLod([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [CitizenInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInfo) info)

###### public void RenderOverlay([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, ushort instanceID, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color)

###### public void CheckOverlayAlpha(ref float alpha)

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) GetSmoothPosition(ushort instanceID)

###### public void GetSmoothPosition(ushort instanceID, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, out [UnityEngine.Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) rotation)

###### public [CitizenInstance.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance.Frame) GetLastFrameData()

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) GetLastFramePosition()

###### public [CitizenInstance.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance.Frame) GetFrameData(uint simulationFrame)

###### public void SetFrameData(uint simulationFrame, [CitizenInstance.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance.Frame) data)

###### public void Spawn(ushort instanceID)

###### public void Unspawn(ushort instanceID)

###### public bool RayCast(ushort instanceID, [ColossalFramework.Math.Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) ray, [CitizenInstance.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance.Flags) ignoreFlags, out float t)

