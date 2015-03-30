# [EconomyManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager)
**Base Class**: SimulationManagerBase<[EconomyManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager), [EconomyProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyProperties)>  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### private int[] m_taxRates

###### private int[] m_serviceBudget

###### private int m_taxMultiplier

###### private long[] m_expenses

###### private long[] m_loanExpenses

###### private long[] m_policyExpenses

###### private long[] m_totalExpenses

###### private long[] m_income

###### private long[] m_totalIncome

###### private EconomyManager.Loan[] m_loans

###### private long m_cashAmount

###### private long m_cashDelta

###### private long m_lastCashAmount

###### private long m_lastCashDelta

###### private uint m_lastBailoutFrame

###### private int m_bailoutAccepted

###### private bool m_bailoutShowing

###### public [EconomyWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyWrapper) m_EconomyWrapper

###### public [GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) m_economyNotUsedGuide

###### public [GenericGuide](https://github.com/cities-skylines/Assembly-CSharp/wiki/GenericGuide) m_loanNeededGuide

###### public const int PrivateClassCount = 85

###### public const int PublicClassCount = 17

###### public const int TotalClassCount = 102

###### public const int MAX_LOANS = 3

## Properties
###### public long LastCashAmount { get; }

###### public long LastCashDelta { get; }

###### public long InternalCashAmount { get; }

## Methods
###### public string GetBankName(int index)

###### public bool GetLoanInfo(int index, out EconomyManager.LoanInfo[] infos)

###### protected void Awake()

###### private void OnDestroy()

###### private void CreateRelay()

###### private void ReleaseRelay()

###### public void InitializeProperties([EconomyProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyProperties) properties)

###### private void ShowBailoutWindow()

###### public bool GetLoan(int index, out [EconomyManager.Loan](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager.Loan) loan)

###### public int CountLoans()

###### public System.Collections.Generic.IEnumerator<bool> TakeNewLoan(int index, int amount, int interest, int length)

###### public System.Collections.Generic.IEnumerator<bool> PayLoanNow(int index)

###### public System.Collections.Generic.IEnumerator<bool> AcceptBailout()

###### public System.Collections.Generic.IEnumerator<bool> RejectBailout()

###### public int GetBudget([ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService)

###### public int GetBudget([ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) itemClass)

###### public void SetBudget([ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, int budget)

###### public void SetBudget([ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) itemClass, int budget)

###### public int GetTaxRate([ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) itemClass)

###### public int GetTaxRate([ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) itemClass, [DistrictPolicies.Taxation](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Taxation) taxationPolicies)

###### public int GetTaxRate([ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

###### public int GetTaxRate([ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level, [DistrictPolicies.Taxation](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Taxation) taxationPolicies)

###### public void SetTaxRate([ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level, int rate)

###### public void SetTaxRate([ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) itemClass, int rate)

###### public void GetIncomeAndExpenses([ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level, out long income, out long expenses)

###### public void GetIncomeAndExpenses([ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) itemClass, out long income, out long expenses)

###### public long GetLoanExpenses()

###### public long GetPolicyExpenses()

###### private void GetIncomeAndExpensesImpl([ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level, ref long income, ref long expenses)

###### private void GetCurrentIncomeAndExpensesImpl([ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level, ref long income, ref long expenses)

###### public int PeekResource([EconomyManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager.Resource) resource, int amount)

###### public int FetchResource([EconomyManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager.Resource) resource, int amount, [ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) itemClass)

###### public int FetchResource([EconomyManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager.Resource) resource, int amount, [ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

###### public int AddResource([EconomyManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager.Resource) resource, int amount, [ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) itemClass)

###### public int AddResource([EconomyManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager.Resource) resource, int amount, [ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) itemClass, [DistrictPolicies.Taxation](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Taxation) taxationPolicies)

###### public int AddResource([EconomyManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager.Resource) resource, int amount, [ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

###### public int AddResource([EconomyManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager.Resource) resource, int amount, [ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level, [DistrictPolicies.Taxation](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Taxation) taxationPolicies)

###### protected void SimulationStepImpl(int subStep)

###### public void GetData(FastList<[ColossalFramework.IO.IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)> data)

###### public void UpdateData([SimulationManager.UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### private static int PrivateClassIndex([ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) itemClass)

###### private static int PrivateClassIndex([ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

###### private static int PublicClassIndex([ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) itemClass)

###### private static int PublicClassIndex([ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService)

###### private static int ClassIndex([ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) itemClass)

###### private static int ClassIndex([ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

###### private void <ShowBailoutWindow>m__138([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int ret)

###### private void <SimulationStepImpl>m__139()

###### string ISimulationManager.GetName()

###### [ThreadProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadProfiler) ISimulationManager.GetSimulationProfiler()

###### void ISimulationManager.SimulationStep(int subStep)

