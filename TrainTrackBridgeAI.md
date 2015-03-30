# [TrainTrackBridgeAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/TrainTrackBridgeAI)
**Base Class**: [TrainTrackBaseAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/TrainTrackBaseAI)  

## Fields
###### public [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) m_bridgePillarInfo

###### public [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) m_middlePillarInfo

###### public int m_elevationCost

###### public float m_bridgePillarOffset

###### public float m_middlePillarOffset

###### public bool m_doubleLength

###### public bool m_canModify

## Methods
###### public bool ColorizeProps([InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public int GetConstructionCost([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startPos, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) endPos, float startHeight, float endHeight)

###### public void GetNodeBuilding(ushort nodeID, ref [NetNode](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetNode) data, out [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) building, out float heightOffset)

###### public float GetNodeInfoPriority(ushort segmentID, ref [NetSegment](https://github.com/cities-skylines/Assembly-CSharp/wiki/NetSegment) data)

###### public bool RequireDoubleSegments()

###### public bool CanModify()

