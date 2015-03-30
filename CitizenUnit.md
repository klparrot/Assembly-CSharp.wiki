# public struct [CitizenUnit](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenUnit)
**Base Class**: ValueType  

## Fields
###### public uint m_citizen0

###### public uint m_citizen1

###### public uint m_citizen2

###### public uint m_citizen3

###### public uint m_citizen4

###### public uint m_nextUnit

###### public [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenUnit.Flags) m_flags

###### public ushort m_building

###### public ushort m_vehicle

###### public ushort m_goods

## Methods
###### public [Location](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Location) GetLocation()

###### public uint GetCitizen(int index)

###### public void SimulationStep(uint unitID)

###### public void SetBuildingAfterLoading(uint unitID, ushort building, uint version)

###### public void SetVehicleAfterLoading(ushort vehicle)

###### public void SetWealthLevel([Wealth](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Wealth) wealthLevel)

###### public void GetCitizenHomeBehaviour(ref [BehaviourData](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.BehaviourData) behaviour, ref int aliveCount, ref int totalCount)

###### public void GetCitizenWorkBehaviour(ref [BehaviourData](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.BehaviourData) behaviour, ref int aliveCount, ref int totalCount)

###### public void GetCitizenStudentBehaviour(ref [BehaviourData](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.BehaviourData) behaviour, ref int aliveCount, ref int totalCount)

###### public void GetCitizenVisitBehaviour(ref [BehaviourData](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.BehaviourData) behaviour, ref int aliveCount, ref int totalCount)

###### public bool ContainsCitizen(uint citizen)

###### public bool Empty()

###### public bool Full()

