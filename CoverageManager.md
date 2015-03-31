# public class [CoverageManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/CoverageManager)
**Base Class**: [SimulationManagerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManagerBase`2)\<[CoverageManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/CoverageManager), [CoverageProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/CoverageProperties)\>  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### private ushort[] m_nodes

###### private float[] m_distances

###### private int m_firstNode

###### private int m_lastNode

###### private object m_lockObject

###### private bool m_needCoverage

###### private bool m_isReady

###### private bool m_pending

###### private [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) m_service

###### private [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) m_subService

###### private [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) m_level

###### private float m_fadeLength

###### private bool m_invertDirection

###### private [BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) m_buildingInfo

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_buildingPosition

###### private float m_buildingAngle

###### private ushort m_ignoreBuilding

## Methods
###### protected void Awake()

###### private void Update()

###### public bool WaitingForIt()

###### public void SetMode([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level, float fadeLength, bool invertDirection)

###### public void SetBuilding([BuildingInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingInfo) info, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float angle, ushort ignoreBuilding)

###### public byte FindFireCoverage([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position)

###### protected void SimulationStepImpl(int subStep)

###### private void UpdateCoverage()

###### private void AddNode(ushort nodeID, float distance)

###### public void CoverageUpdated([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

###### string ISimulationManager.GetName()

###### [ThreadProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadProfiler) ISimulationManager.GetSimulationProfiler()

###### void ISimulationManager.SimulationStep(int subStep)

