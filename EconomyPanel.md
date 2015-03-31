# public class [EconomyPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyPanel)
**Base Class**: [ToolsModifierControl](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolsModifierControl)  

## Fields
###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) m_BackDividerColor

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) m_BackDividerAltColor

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) m_TakenLoanColor

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) m_AvailableLoanColor

###### public [AudioClip](http://docs.unity3d.com/ScriptReference/AudioClip.html) m_SwooshInSound

###### public [AudioClip](http://docs.unity3d.com/ScriptReference/AudioClip.html) m_SwooshOutSound

###### public [AudioClip](http://docs.unity3d.com/ScriptReference/AudioClip.html) m_BudgetSliderSound

###### public [AudioClip](http://docs.unity3d.com/ScriptReference/AudioClip.html) m_TaxesSliderSound

###### public float m_SafeMargin

###### public float m_ShowHideTime

###### public [EasingType](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.EasingType) m_ShowEasingType

###### public [EasingType](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.EasingType) m_HideEasingType

###### private [UITabContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITabContainer) m_MainPanel

###### private [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_LoansTab

###### private bool m_EnableAudio

###### private [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_IncomeTooltipIndustrial

###### private [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_IncomeTooltipResidential

###### private [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_IncomeTooltipCommercial

###### private [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_IncomeTooltipPublicTransport

###### private [UITextComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextComponent) m_PoliciesExpenses

###### private [UITextComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextComponent) m_LoansExpenses

###### private [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_CloseButton

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_SavePosition

###### private [UICurrencyWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/UICurrencyWrapper) m_ExpensesLoansTotal

###### private [UICurrencyWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/UICurrencyWrapper) m_ExpensesPoliciesTotal

###### private [IncomeExpensesPoll[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyPanel.IncomeExpensesPoll) basicExpensesPolls

###### private [IncomeExpensesPoll[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyPanel.IncomeExpensesPoll) basicIncomePolls

###### private [IncomeExpensesPoll[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyPanel.IncomeExpensesPoll) residentialDetailIncomePolls

###### private [IncomeExpensesPoll[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyPanel.IncomeExpensesPoll) residentialLowDetailIncomePolls

###### private [IncomeExpensesPoll[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyPanel.IncomeExpensesPoll) residentialHighDetailIncomePolls

###### private [IncomeExpensesPoll[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyPanel.IncomeExpensesPoll) publicTransportDetailIncomePolls

###### private [IncomeExpensesPoll[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyPanel.IncomeExpensesPoll) publicTransportDetailExpensesPolls

###### private [IncomeExpensesPoll[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyPanel.IncomeExpensesPoll) commercialDetailIncomePolls

###### private [IncomeExpensesPoll[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyPanel.IncomeExpensesPoll) commercialLowDetailIncomePolls

###### private [IncomeExpensesPoll[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyPanel.IncomeExpensesPoll) commercialHighDetailIncomePolls

###### private [IncomeExpensesPoll[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyPanel.IncomeExpensesPoll) industrialDetailIncomePolls

###### private [IncomeExpensesPoll[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyPanel.IncomeExpensesPoll) officeDetailIncomePolls

###### private [IncomeExpensesPoll[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyPanel.IncomeExpensesPoll) budgetExpensesPolls

###### private static int sDefaultBudget

###### private static int sDefaultTaxes

###### private static string kBudgetItemTemplate

###### private static string kTaxesItemTemplate

###### private static [PositionData`1[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.PositionData`1) kServices

###### private static [PositionData`1[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.PositionData`1) kSubServices

###### private static [PositionData`1[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.PositionData`1) kZones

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

## Constructors
###### static EconomyPanel()

## Methods
###### private void OnTooltipIndustrialTotal([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnTooltipOfficeTotal([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void InitializePolls()

###### private void InitializeIncomeExpenses()

###### private void UpdateIncomeExpenses()

###### private void Awake()

###### private void Start()

###### private void RefreshPanel()

###### protected static string GetUnlockText([Feature](https://github.com/cities-skylines/Assembly-CSharp/wiki/UnlockManager.Feature) feature)

###### private void OnEnable()

###### private void OnDisable()

###### private void OnLevelLoaded([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### private void OnLevelUnloaded()

###### public void SetParentButton([UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) button)

###### internal void Show(int tabIndex)

###### internal void Hide()

###### public void OnCloseButton()

###### private void Update()

###### private IEnumerator TakeLoanSim(int index, int amount, int interest, int length)

###### private IEnumerator PayLoanNow(int index)

###### private void TakeLoan(int id)

###### public void TakeLoan1()

###### public void TakeLoan2()

###### public void TakeLoan3()

###### private bool IsLoanUnlocked(int i)

###### private void InitializeLoansTab()

###### private string GetUnlockText(int i)

###### private void PopulateLoansTab()

###### private void PopulateTaxesTab()

###### private float GetTaxRate([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level)

###### private void SetTaxRate([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level, float budget)

###### private [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) AddEntry([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) container, int i, string name, string localizedName, string spriteName, bool isUnlocked)

###### private void PopulateBudgetTab()

###### private float GetBudget([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService)

###### private void SetBudget([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, float budget)

###### private void OnTooltipResidentialTotal([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnTooltipResidentialLow([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnTooltipResidentialHigh([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnTooltipPublicTransportIncome([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnTooltipPublicTransportExpenses([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnTooltipCommercialTotal([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnTooltipCommercialHigh([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void OnTooltipCommercialLow([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

