# public struct [Citizen](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen)
**Base Class**: ValueType  

## Fields
###### public [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Flags) m_flags

###### public ushort m_homeBuilding

###### public ushort m_workBuilding

###### public ushort m_visitBuilding

###### public ushort m_vehicle

###### public ushort m_parkedVehicle

###### public ushort m_instance

###### public byte m_health

###### public byte m_wellbeing

###### public byte m_age

###### public byte m_family

###### public const int GENDER_COUNT = 2

###### public const int WEALTH_COUNT = 3

###### public const int AGEPHASE_COUNT = 14

###### public const int AGE_LIMIT_CHILD = 15

###### public const int AGE_LIMIT_TEEN = 45

###### public const int AGE_LIMIT_YOUNG = 90

###### public const int AGE_LIMIT_ADULT = 180

###### public const int AGE_LIMIT_SENIOR = 240

###### public const int AGE_LIMIT_FINAL = 255

## Properties
###### public bool Sick { get; set; }

###### public bool Dead { get; set; }

###### public int Age { get; set; }

###### public bool Education1 { get; set; }

###### public bool Education2 { get; set; }

###### public bool Education3 { get; set; }

###### public [Education](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Education) EducationLevel { get; }

###### public [Location](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Location) CurrentLocation { get; set; }

###### public [Wealth](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Wealth) WealthLevel { get; set; }

###### public int NoElectricity { get; set; }

###### public int NoWater { get; set; }

###### public int NoSewage { get; set; }

###### public int BadHealth { get; set; }

###### public int Unemployed { get; set; }

## Methods
###### public [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) GetCurrentSchoolLevel(uint citizenID)

###### public static [Gender](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Gender) GetGender(uint citizenID)

###### public [CitizenInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInfo) GetCitizenInfo(uint citizenID)

###### public void SetLocationByBuilding(uint citizenID, ushort buildingID)

###### public ushort GetBuildingByLocation()

###### public void SetHome(uint citizenID, ushort buildingID, uint unitID)

###### public void SetWorkplace(uint citizenID, ushort buildingID, uint unitID)

###### public void SetStudentplace(uint citizenID, ushort buildingID, uint unitID)

###### public void SetVisitplace(uint citizenID, ushort buildingID, uint unitID)

###### public void SetVehicle(uint citizenID, ushort vehicleID, uint unitID)

###### public void SetParkedVehicle(uint citizenID, ushort parkedVehicleID)

###### public uint GetContainingUnit(uint citizenID, uint units, [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenUnit.Flags) flag)

###### public bool AddToUnits(uint citizenID, uint units, [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenUnit.Flags) flag)

###### public bool AddToUnit(uint citizenID, ref [CitizenUnit](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenUnit) data)

###### public bool RemoveFromUnits(uint citizenID, uint units, [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenUnit.Flags) flag)

###### public bool RemoveFromUnit(uint citizenID, ref [CitizenUnit](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenUnit) data)

###### public static [Health](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Health) GetHealthLevel(int health)

###### public static [Wellbeing](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Wellbeing) GetWellbeingLevel([Education](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Education) education, int wellbeing)

###### public static int GetHappiness(int health, int wellbeing)

###### public static [Happiness](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Happiness) GetHappinessLevel(int happiness)

###### public static [AgeGroup](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.AgeGroup) GetAgeGroup(int age)

###### public static [AgePhase](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.AgePhase) GetAgePhase([Education](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Education) education, int age)

###### public static [Wealth](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Wealth) GetWealthLevel([Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) homeLevel)

###### public static int GetWorkProbability([Wellbeing](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Wellbeing) wellbeingLevel, [Wealth](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Wealth) wealthLevel)

###### public static int GetWorkEfficiency([Health](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Health) healthLevel)

###### public static int GetCrimeRate(int unemploymentLength)

###### public static int GetIncomeRate([AgePhase](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.AgePhase) agePhase, int unemploymentLength)

###### public static int GetHealthCareRequirement([AgePhase](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.AgePhase) agePhase)

###### public static int GetDeathCareRequirement([AgePhase](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.AgePhase) agePhase)

###### public static int GetPoliceDepartmentRequirement([AgePhase](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.AgePhase) agePhase)

###### public static int GetFireDepartmentRequirement([AgePhase](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.AgePhase) agePhase)

###### public static int GetEducationRequirement([AgePhase](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.AgePhase) agePhase)

###### public static int GetEntertainmentRequirement([AgePhase](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.AgePhase) agePhase)

###### public static int GetTransportRequirement([AgePhase](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.AgePhase) agePhase)

###### public static int GetWorkRequirement([AgePhase](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.AgePhase) agePhase)

###### public static int GetMaxCrimeRate([Wellbeing](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Wellbeing) happinessLevel)

###### public static int GetElectricityConsumption([Education](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Education) educationLevel)

###### public static int GetWaterConsumption([Education](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Education) educationLevel)

###### public static int GetSewageAccumulation([Education](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Education) educationLevel)

###### public static int GetGarbageAccumulation([Education](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Education) educationLevel)

###### public void GetCitizenHomeBehaviour(ref [BehaviourData](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.BehaviourData) behaviour, ref int aliveCount, ref int totalCount)

###### public void GetCitizenWorkBehaviour(ref [BehaviourData](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.BehaviourData) behaviour, ref int aliveCount, ref int totalCount)

###### public void GetCitizenStudentBehaviour(ref [BehaviourData](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.BehaviourData) behaviour, ref int aliveCount, ref int totalCount)

###### public void GetCitizenVisitBehaviour(ref [BehaviourData](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.BehaviourData) behaviour, ref int aliveCount, ref int totalCount)

