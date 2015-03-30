# [EconomyWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyWrapper)
**Implements**: [ICities.IEconomy](https://github.com/cities-skylines/ICities/wiki/ICities.IEconomy)  

## Fields
###### private [EconomyManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager) m_economyManager

###### private System.Collections.Generic.List<[ICities.IEconomyExtension](https://github.com/cities-skylines/ICities/wiki/ICities.IEconomyExtension)> m_EconomyExtensions

## Properties
###### public [ICities.IManagers](https://github.com/cities-skylines/ICities/wiki/ICities.IManagers) managers { get; }

###### public long currentMoneyAmount { get; }

###### public long internalMoneyAmount { get; }

## Methods
###### private void GetImplementations()

###### public void Release()

###### private void OnEconomyExtensionsCreated()

###### private void OnEconomyExtensionsReleased()

###### private [ICities.EconomyResource](https://github.com/cities-skylines/ICities/wiki/ICities.EconomyResource) Convert([EconomyManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager.Resource) resource)

###### public long OnUpdateMoneyAmount(long internalCashAmount)

###### public bool OnPeekResource([EconomyManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager.Resource) resource, ref int amount)

###### public void OnFetchResource([EconomyManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager.Resource) resource, ref int amount, [ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

###### public void OnAddResource([EconomyManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager.Resource) resource, ref int amount, [ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

###### public void OnGetConstructionCost(ref int amount, [ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

###### public void OnGetMaintenanceCost(ref int amount, [ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

###### public void OnGetRelocationCost(int constructionCost, ref int relocationCost, [ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

###### public void OnGetRefundAmount(int constructionCost, ref int refundAmount, [ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

