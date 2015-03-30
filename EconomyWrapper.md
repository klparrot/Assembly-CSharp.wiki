# public class [EconomyWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyWrapper)
**Implements**: [IEconomy](https://github.com/cities-skylines/ICities/wiki/ICities.IEconomy)  

## Fields
###### private [EconomyManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager) m_economyManager

###### private List\<[IEconomyExtension](https://github.com/cities-skylines/ICities/wiki/ICities.IEconomyExtension)\> m_EconomyExtensions

## Properties
###### public [IManagers](https://github.com/cities-skylines/ICities/wiki/ICities.IManagers) managers { get; }

###### public long currentMoneyAmount { get; }

###### public long internalMoneyAmount { get; }

## Constructors
###### public EconomyWrapper([EconomyManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager) economyManager)

## Methods
###### private void GetImplementations()

###### public void Release()

###### private void OnEconomyExtensionsCreated()

###### private void OnEconomyExtensionsReleased()

###### private [EconomyResource](https://github.com/cities-skylines/ICities/wiki/ICities.EconomyResource) Convert([Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager.Resource) resource)

###### public long OnUpdateMoneyAmount(long internalCashAmount)

###### public bool OnPeekResource([Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager.Resource) resource, ref int amount)

###### public void OnFetchResource([Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager.Resource) resource, ref int amount, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

###### public void OnAddResource([Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager.Resource) resource, ref int amount, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

###### public void OnGetConstructionCost(ref int amount, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

###### public void OnGetMaintenanceCost(ref int amount, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

###### public void OnGetRelocationCost(int constructionCost, ref int relocationCost, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

###### public void OnGetRefundAmount(int constructionCost, ref int refundAmount, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

