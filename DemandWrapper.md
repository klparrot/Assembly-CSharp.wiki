# [DemandWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/DemandWrapper)
**Implements**: [ICities.IDemand](https://github.com/cities-skylines/ICities/wiki/ICities.IDemand)  

## Fields
###### private System.Collections.Generic.List<[ICities.IDemandExtension](https://github.com/cities-skylines/ICities/wiki/ICities.IDemandExtension)> m_DemandExtensions

## Properties
###### public [ICities.IManagers](https://github.com/cities-skylines/ICities/wiki/ICities.IManagers) managers { get; }

## Methods
###### private void GetImplementations()

###### public void Release()

###### private void OnDemandExtensionsCreated()

###### private void OnDemandExtensionsReleased()

###### public void OnCalculateResidentialDemand(ref int demand)

###### public void OnCalculateCommercialDemand(ref int demand)

###### public void OnCalculateWorkplaceDemand(ref int demand)

###### public void OnUpdateDemand(int lastDemand, ref int nextDemand, int targetDemand)

