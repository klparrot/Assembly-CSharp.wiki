# [EconomyPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyPanel)
**Base Class**: [ToolsModifierControl](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolsModifierControl)  

## Fields
###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) m_BackDividerColor

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) m_BackDividerAltColor

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) m_TakenLoanColor

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) m_AvailableLoanColor

###### public [UnityEngine.AudioClip](http://docs.unity3d.com/ScriptReference/AudioClip.html) m_SwooshInSound

###### public [UnityEngine.AudioClip](http://docs.unity3d.com/ScriptReference/AudioClip.html) m_SwooshOutSound

###### public [UnityEngine.AudioClip](http://docs.unity3d.com/ScriptReference/AudioClip.html) m_BudgetSliderSound

###### public [UnityEngine.AudioClip](http://docs.unity3d.com/ScriptReference/AudioClip.html) m_TaxesSliderSound

###### public float m_SafeMargin

###### public float m_ShowHideTime

###### public [ColossalFramework.EasingType](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.EasingType) m_ShowEasingType

###### public [ColossalFramework.EasingType](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.EasingType) m_HideEasingType

###### private [ColossalFramework.UI.UITabContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITabContainer) m_MainPanel

###### private [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_LoansTab

###### private bool m_EnableAudio

###### private [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_IncomeTooltipIndustrial

###### private [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_IncomeTooltipResidential

###### private [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_IncomeTooltipCommercial

###### private [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_IncomeTooltipPublicTransport

###### private [ColossalFramework.UI.UITextComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextComponent) m_PoliciesExpenses

###### private [ColossalFramework.UI.UITextComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextComponent) m_LoansExpenses

###### private [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_CloseButton

###### private [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_SavePosition

###### private [UICurrencyWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/UICurrencyWrapper) m_ExpensesLoansTotal

###### private [UICurrencyWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/UICurrencyWrapper) m_ExpensesPoliciesTotal

###### private EconomyPanel.IncomeExpensesPoll[] basicExpensesPolls

###### private EconomyPanel.IncomeExpensesPoll[] basicIncomePolls

###### private EconomyPanel.IncomeExpensesPoll[] residentialDetailIncomePolls

###### private EconomyPanel.IncomeExpensesPoll[] residentialLowDetailIncomePolls

###### private EconomyPanel.IncomeExpensesPoll[] residentialHighDetailIncomePolls

###### private EconomyPanel.IncomeExpensesPoll[] publicTransportDetailIncomePolls

###### private EconomyPanel.IncomeExpensesPoll[] publicTransportDetailExpensesPolls

###### private EconomyPanel.IncomeExpensesPoll[] commercialDetailIncomePolls

###### private EconomyPanel.IncomeExpensesPoll[] commercialLowDetailIncomePolls

###### private EconomyPanel.IncomeExpensesPoll[] commercialHighDetailIncomePolls

###### private EconomyPanel.IncomeExpensesPoll[] industrialDetailIncomePolls

###### private EconomyPanel.IncomeExpensesPoll[] officeDetailIncomePolls

###### private EconomyPanel.IncomeExpensesPoll[] budgetExpensesPolls

###### private static int sDefaultBudget

###### private static int sDefaultTaxes

###### private static string kBudgetItemTemplate

###### private static string kTaxesItemTemplate

###### private static ColossalFramework.PositionData`1[ItemClass.Service][] kServices

###### private static ColossalFramework.PositionData`1[ItemClass.SubService][] kSubServices

###### private static ColossalFramework.PositionData`1[ItemClass.Zone][] kZones

## Properties
###### public float taxRateResidentialLow { get; set; }

###### public float taxRateResidentialHigh { get; set; }

###### public float taxRateCommercialLow { get; set; }

###### public float taxRateCommercialHigh { get; set; }

###### public float taxRateIndustrial { get; set; }

###### public float taxRateOffice { get; set; }

###### public float budgetEducation { get; set; }

###### public float budgetFireDepartment { get; set; }

###### public float budgetGarbage { get; set; }

###### public float budgetHealthcare { get; set; }

###### public float budgetMonuments { get; set; }

###### public float budgetBeautification { get; set; }

###### public float budgetPublicTransport { get; set; }

###### public float budgetPolice { get; set; }

###### public float budgetElectricity { get; set; }

###### public float budgetWaterAndSewage { get; set; }

###### public float budgetBus { get; set; }

###### public float budgetMetro { get; set; }

###### public float budgetPlane { get; set; }

###### public float budgetTrain { get; set; }

###### public float budgetShip { get; set; }

###### public string expensesRoadsTotal { get; }

###### public string expensesElectricityTotal { get; }

###### public string expensesWaterAndSewageTotal { get; }

###### public string expensesGarbageTotal { get; }

###### public string expensesHealthcareTotal { get; }

###### public string expensesFireDepartmentTotal { get; }

###### public string expensesPoliceTotal { get; }

###### public string expensesEducationTotal { get; }

###### public string expensesMonumentsTotal { get; }

###### public string expensesBeautificationTotal { get; }

###### public string expensesBusTotal { get; }

###### public string expensesMetroTotal { get; }

###### public string expensesTrainTotal { get; }

###### public string expensesShipTotal { get; }

###### public string expensesPlaneTotal { get; }

###### public string expensesLoansTotal { get; }

###### public string expensesPoliciesTotal { get; }

###### public bool isVisible { get; }

## Methods
###### private void OnTooltipIndustrialTotal([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnTooltipOfficeTotal([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void InitializePolls()

###### private void InitializeIncomeExpenses()

###### private void UpdateIncomeExpenses()

###### private void Awake()

###### private void Start()

###### private void RefreshPanel()

###### protected static string GetUnlockText([UnlockManager.Feature](https://github.com/cities-skylines/Assembly-CSharp/wiki/UnlockManager.Feature) feature)

###### private void OnEnable()

###### private void OnDisable()

###### private void OnLevelLoaded([SimulationManager.UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### private void OnLevelUnloaded()

###### public void SetParentButton([ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) button)

###### void Show(int tabIndex)

###### void Hide()

###### public void OnCloseButton()

###### private void Update()

###### private void <Show>m__73(float val)

###### private void <Hide>m__75(float val)

###### private void <Hide>m__76()

###### private System.Collections.IEnumerator TakeLoanSim(int index, int amount, int interest, int length)

###### private System.Collections.IEnumerator PayLoanNow(int index)

###### private void TakeLoan(int id)

###### public void TakeLoan1()

###### public void TakeLoan2()

###### public void TakeLoan3()

###### private bool IsLoanUnlocked(int i)

###### private void InitializeLoansTab()

###### private string GetUnlockText(int i)

###### private void PopulateLoansTab()

###### private void PopulateTaxesTab()

###### private float GetTaxRate([ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

###### private void SetTaxRate([ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [ItemClass.Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level, float budget)

###### private [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) AddEntry([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) container, int i, string name, string localizedName, string spriteName, bool isUnlocked)

###### private void PopulateBudgetTab()

###### private float GetBudget([ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService)

###### private void SetBudget([ItemClass.Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [ItemClass.SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, float budget)

###### private void OnTooltipResidentialTotal([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnTooltipResidentialLow([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnTooltipResidentialHigh([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnTooltipPublicTransportIncome([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnTooltipPublicTransportExpenses([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnTooltipCommercialTotal([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnTooltipCommercialHigh([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnTooltipCommercialLow([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

