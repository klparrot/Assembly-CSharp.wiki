# [TransportLine](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportLine)
**Base Class**: System.ValueType  

## Fields
###### public [TransportPassengerData](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportPassengerData) m_passengers

###### public [UnityEngine.Bounds](http://docs.unity3d.com/ScriptReference/Bounds.html) m_bounds

###### public [TransportLine.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportLine.Flags) m_flags

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_color

###### public ushort m_lineNumber

###### public ushort m_stops

###### public ushort m_vehicles

###### public ushort m_infoIndex

## Properties
###### public [TransportInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportInfo) Info { get; set; }

###### public bool Complete { get; }

## Methods
###### public void RenderLine([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, int layerMask, ushort lineID)

###### public void AddVehicle(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data, bool findTargetStop)

###### public void RemoveVehicle(ushort vehicleID, ref [Vehicle](https://github.com/cities-skylines/Assembly-CSharp/wiki/Vehicle) data)

###### public int CountStops(ushort lineID)

###### public ushort GetStop(int index)

###### public int CountVehicles(ushort lineID)

###### public ushort GetVehicle(int index)

###### public void AddWaveEvent([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position1, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position2, int accumulation1, int accumulation2)

###### public bool AddStop(ushort lineID, int index, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, bool fixedPlatform)

###### public bool CanAddStop(ushort lineID, int addIndex, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position)

###### public bool CanMoveStop(ushort lineID, int index, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) newPos)

###### public void CopyMissingPaths(ushort source)

###### public void ClearStops(ushort lineID)

###### public void SetVehicleTargetStop(ushort lineID, ushort oldStop, ushort newStop)

###### public bool MoveStop(ushort lineID, int index, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) newPos, bool fixedPlatform)

###### public bool MoveStop(ushort lineID, int index, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) newPos, bool fixedPlatform, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) oldPos)

###### public bool RemoveStop(ushort lineID, int index)

###### public bool RemoveStop(ushort lineID, int index, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position)

###### public void CloneLine(ushort lineID, ushort source)

###### private bool CreateNode(ushort lineID, out ushort node, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, bool fixedPlatform)

###### private bool CreateSegment(out ushort segment, ushort startNode, ushort endNode)

###### public ushort GetLastStop()

###### public static ushort GetNextStop(ushort stop)

###### public static ushort GetPrevStop(ushort stop)

###### public static ushort GetNextSegment(ushort stop)

###### public static ushort GetPrevSegment(ushort stop)

###### public void GetStopProgress(ushort targetID, out float min, out float max, out float total)

###### public void SimulationStep(ushort lineID)

###### public bool UpdatePaths(ushort lineID)

###### private bool UpdateSegment(ushort lineID, ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data)

###### private bool StartPathFind(ushort lineID, ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data)

###### public bool UpdateMeshData(ushort lineID)

###### public static bool CalculatePathSegmentCount(uint path, ref int segmentCount, ref int curveCount, ref float totalLength)

###### public static void FillPathSegments(uint path, [RenderGroup.MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) meshData, ColossalFramework.Math.Bezier3[] curves, ref int segmentIndex, ref int curveIndex, ref float currentLength, float lengthScale, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) minPos, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) maxPos)

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor()

###### private static [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) CalculateVertexColor([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) vertex, [ColossalFramework.Math.Bezier3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Bezier3) bezier)

###### private static [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) CalculateVertexColor([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) vertex, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position)

###### public static void FillPathSegment([ColossalFramework.Math.Bezier3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Bezier3) bezier, [RenderGroup.MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) meshData, ColossalFramework.Math.Bezier3[] curves, int segmentIndex, int curveIndex, float startOffset, float endOffset, float halfWidth, float halfHeight)

###### public static void FillPathNode([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [RenderGroup.MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) meshData, int segmentIndex)

