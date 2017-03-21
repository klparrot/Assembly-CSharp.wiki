# public class [DemandWrapper](https://github.com/klparrot/Assembly-CSharp/wiki/DemandWrapper)
**Implements**: [IDemand](https://github.com/klparrot/ICities/wiki/ICities.IDemand)  

## Fields
###### private List\<[IDemandExtension](https://github.com/klparrot/ICities/wiki/ICities.IDemandExtension)\> m_DemandExtensions

## Properties
###### public [IManagers](https://github.com/klparrot/ICities/wiki/ICities.IManagers) managers { get; }

## Constructors
###### public DemandWrapper([ZoneManager](https://github.com/klparrot/Assembly-CSharp/wiki/ZoneManager) zoneManager)

## Methods
###### private void GetImplementations()

###### public void Release()

###### private void OnDemandExtensionsCreated()

###### private void OnDemandExtensionsReleased()

###### public void OnCalculateResidentialDemand(ref int demand)

###### public void OnCalculateCommercialDemand(ref int demand)

###### public void OnCalculateWorkplaceDemand(ref int demand)

###### public void OnUpdateDemand(int lastDemand, ref int nextDemand, int targetDemand)

