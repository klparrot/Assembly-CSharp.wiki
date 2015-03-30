# sealed class [IncomeExpensesPoll](https://github.com/cities-skylines/Assembly-CSharp/wiki/EconomyPanel.IncomeExpensesPoll)

## Fields
###### private [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) m_Service

###### private [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) m_SubService

###### private [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) m_Level

###### private long m_Income

###### private long m_Expenses

###### private string m_IncomeString

###### private string m_ExpensesString

###### private bool m_Bound

###### private string m_IncomeFieldName

###### private string m_ExpensesFieldName

###### private [UITextComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextComponent) m_IncomeField

###### private [UITextComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextComponent) m_ExpensesField

## Properties
###### public string incomeString { get; }

###### public string expensesString { get; }

###### public double income { get; }

###### public double expenses { get; }

## Constructors
###### public IncomeExpensesPoll([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, string incomeFieldName, string expensesFieldName)

###### public IncomeExpensesPoll([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, string incomeFieldName, string expensesFieldName)

###### public IncomeExpensesPoll([Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) service, [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) subService, [Level](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Level) level, string incomeFieldName, string expensesFieldName)

## Methods
###### public void Poll(string moneyFormat, CultureInfo moneyLocale)

###### public void Update([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) root)

