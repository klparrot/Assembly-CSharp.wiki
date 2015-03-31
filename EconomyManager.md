# public class [EconomyManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager)
**Base Class**: [SimulationManagerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManagerBase`2)\<[EconomyManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager), [EconomyProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyProperties)\>  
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

###### private [Loan[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager.Loan) m_loans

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

###### public bool GetLoanInfo(int index, out [LoanInfo[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager.LoanInfo) infos)

###### protected void Awake()

###### private void OnDestroy()

###### private void CreateRelay()

###### private void ReleaseRelay()

###### public void InitializeProperties([EconomyProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyProperties) properties)

###### private void ShowBailoutWindow()

###### public bool GetLoan(int index, out [Loan](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager.Loan) loan)

###### public int CountLoans()

###### public IEnumerator\<bool\> TakeNewLoan(int index, int amount, int interest, int length)

###### public IEnumerator\<bool\> PayLoanNow(int index)

###### public IEnumerator\<bool\> AcceptBailout()

###### public IEnumerator\<bool\> RejectBailout()

###### public int GetBudget([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService)

###### public int GetBudget([ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) itemClass)

###### public void SetBudget([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, int budget)

###### public void SetBudget([ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) itemClass, int budget)

###### public int GetTaxRate([ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) itemClass)

###### public int GetTaxRate([ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) itemClass, [Taxation](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Taxation) taxationPolicies)

###### public int GetTaxRate([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

###### public int GetTaxRate([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level, [Taxation](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Taxation) taxationPolicies)

###### public void SetTaxRate([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level, int rate)

###### public void SetTaxRate([ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) itemClass, int rate)

###### public void GetIncomeAndExpenses([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level, out long income, out long expenses)

###### public void GetIncomeAndExpenses([ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) itemClass, out long income, out long expenses)

###### public long GetLoanExpenses()

###### public long GetPolicyExpenses()

###### private void GetIncomeAndExpensesImpl([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level, ref long income, ref long expenses)

###### private void GetCurrentIncomeAndExpensesImpl([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level, ref long income, ref long expenses)

###### public int PeekResource([Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager.Resource) resource, int amount)

###### public int FetchResource([Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager.Resource) resource, int amount, [ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) itemClass)

###### public int FetchResource([Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager.Resource) resource, int amount, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

###### public int AddResource([Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager.Resource) resource, int amount, [ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) itemClass)

###### public int AddResource([Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager.Resource) resource, int amount, [ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) itemClass, [Taxation](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Taxation) taxationPolicies)

###### public int AddResource([Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager.Resource) resource, int amount, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

###### public int AddResource([Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyManager.Resource) resource, int amount, [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level, [Taxation](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Taxation) taxationPolicies)

###### protected void SimulationStepImpl(int subStep)

###### public void GetData([FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)\> data)

###### public void UpdateData([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### private static int PrivateClassIndex([ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) itemClass)

###### private static int PrivateClassIndex([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

###### private static int PublicClassIndex([ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) itemClass)

###### private static int PublicClassIndex([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService)

###### private static int ClassIndex([ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) itemClass)

###### private static int ClassIndex([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

###### string ISimulationManager.GetName()

###### [ThreadProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadProfiler) ISimulationManager.GetSimulationProfiler()

###### void ISimulationManager.SimulationStep(int subStep)

