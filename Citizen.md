# [Citizen](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen)
**Base Class**: System.ValueType  

## Fields
###### public [Citizen.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Flags) m_flags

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

###### public [Citizen.Education](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Education) EducationLevel { get; }

###### public [Citizen.Location](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Location) CurrentLocation { get; set; }

###### public [Citizen.Wealth](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Wealth) WealthLevel { get; set; }

###### public int NoElectricity { get; set; }

###### public int NoWater { get; set; }

###### public int NoSewage { get; set; }

###### public int BadHealth { get; set; }

###### public int Unemployed { get; set; }

## Methods
###### public [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) GetCurrentSchoolLevel(uint citizenID)

###### public static [Citizen.Gender](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Gender) GetGender(uint citizenID)

###### public [CitizenInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInfo) GetCitizenInfo(uint citizenID)

###### public void SetLocationByBuilding(uint citizenID, ushort buildingID)

###### public ushort GetBuildingByLocation()

###### public void SetHome(uint citizenID, ushort buildingID, uint unitID)

###### public void SetWorkplace(uint citizenID, ushort buildingID, uint unitID)

###### public void SetStudentplace(uint citizenID, ushort buildingID, uint unitID)

###### public void SetVisitplace(uint citizenID, ushort buildingID, uint unitID)

###### public void SetVehicle(uint citizenID, ushort vehicleID, uint unitID)

###### public void SetParkedVehicle(uint citizenID, ushort parkedVehicleID)

###### public uint GetContainingUnit(uint citizenID, uint units, [CitizenUnit.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenUnit.Flags) flag)

###### public bool AddToUnits(uint citizenID, uint units, [CitizenUnit.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenUnit.Flags) flag)

###### public bool AddToUnit(uint citizenID, ref [CitizenUnit](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenUnit) data)

###### public bool RemoveFromUnits(uint citizenID, uint units, [CitizenUnit.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenUnit.Flags) flag)

###### public bool RemoveFromUnit(uint citizenID, ref [CitizenUnit](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenUnit) data)

###### public static [Citizen.Health](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Health) GetHealthLevel(int health)

###### public static [Citizen.Wellbeing](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Wellbeing) GetWellbeingLevel([Citizen.Education](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Education) education, int wellbeing)

###### public static int GetHappiness(int health, int wellbeing)

###### public static [Citizen.Happiness](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Happiness) GetHappinessLevel(int happiness)

###### public static [Citizen.AgeGroup](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.AgeGroup) GetAgeGroup(int age)

###### public static [Citizen.AgePhase](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.AgePhase) GetAgePhase([Citizen.Education](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Education) education, int age)

###### public static [Citizen.Wealth](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Wealth) GetWealthLevel([ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) homeLevel)

###### public static int GetWorkProbability([Citizen.Wellbeing](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Wellbeing) wellbeingLevel, [Citizen.Wealth](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Wealth) wealthLevel)

###### public static int GetWorkEfficiency([Citizen.Health](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Health) healthLevel)

###### public static int GetCrimeRate(int unemploymentLength)

###### public static int GetIncomeRate([Citizen.AgePhase](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.AgePhase) agePhase, int unemploymentLength)

###### public static int GetHealthCareRequirement([Citizen.AgePhase](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.AgePhase) agePhase)

###### public static int GetDeathCareRequirement([Citizen.AgePhase](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.AgePhase) agePhase)

###### public static int GetPoliceDepartmentRequirement([Citizen.AgePhase](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.AgePhase) agePhase)

###### public static int GetFireDepartmentRequirement([Citizen.AgePhase](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.AgePhase) agePhase)

###### public static int GetEducationRequirement([Citizen.AgePhase](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.AgePhase) agePhase)

###### public static int GetEntertainmentRequirement([Citizen.AgePhase](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.AgePhase) agePhase)

###### public static int GetTransportRequirement([Citizen.AgePhase](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.AgePhase) agePhase)

###### public static int GetWorkRequirement([Citizen.AgePhase](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.AgePhase) agePhase)

###### public static int GetMaxCrimeRate([Citizen.Wellbeing](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Wellbeing) happinessLevel)

###### public static int GetElectricityConsumption([Citizen.Education](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Education) educationLevel)

###### public static int GetWaterConsumption([Citizen.Education](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Education) educationLevel)

###### public static int GetSewageAccumulation([Citizen.Education](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Education) educationLevel)

###### public static int GetGarbageAccumulation([Citizen.Education](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.Education) educationLevel)

###### public void GetCitizenHomeBehaviour(ref [Citizen.BehaviourData](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.BehaviourData) behaviour, ref int aliveCount, ref int totalCount)

###### public void GetCitizenWorkBehaviour(ref [Citizen.BehaviourData](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.BehaviourData) behaviour, ref int aliveCount, ref int totalCount)

###### public void GetCitizenStudentBehaviour(ref [Citizen.BehaviourData](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.BehaviourData) behaviour, ref int aliveCount, ref int totalCount)

###### public void GetCitizenVisitBehaviour(ref [Citizen.BehaviourData](https://github.com/cities-skylines/Assembly-CSharp/wiki/Citizen.BehaviourData) behaviour, ref int aliveCount, ref int totalCount)

