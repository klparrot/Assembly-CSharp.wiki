# [ParadoxAccountCreate](https://github.com/cities-skylines/Assembly-CSharp/wiki/ParadoxAccountCreate)
**Base Class**: [MenuPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/MenuPanel)  

## Fields
###### public UIComponent[] m_TabFocusList

###### public [UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_Email

###### public [UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_Password

###### public [UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_FirstName

###### public [UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_LastName

###### public [UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_AddressLine1

###### public [UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_AddressLine2

###### public [UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_City

###### public [UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_Zipcode

###### public [UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_Phone

###### public [UITextField](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextField) m_State

###### public [UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_Country

###### public [UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_Language

###### public [UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_Day

###### public [UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_Month

###### public [UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_Year

###### public [UICheckBox](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UICheckBox) m_Legal

###### public [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_Privacy

###### public [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_TermsOfUse

###### public [UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_Create

###### private static string kPdxTermsOfUse

###### private static string kPdxPrivacy

###### public static string emailTemplate

###### public static string landingUrl

###### private static [MouseEventHandler](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.MouseEventHandler) <>f__am$cache18

###### private static [MouseEventHandler](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.MouseEventHandler) <>f__am$cache19

## Methods
###### protected void Initialize()

###### private void InitializeDate()

###### private void GetDaysInMonth()

###### private void OnBirthDateChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int sel)

###### public void OnCreate()

###### protected void OnKeyDown([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIKeyEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

###### private bool ValidateForm()

###### private void Update()

###### private void OnVisibilityChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### private void OnEnterFocus([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIFocusEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIFocusEventParameter) p)

###### private static void <Initialize>m__CA([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) c, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private static void <Initialize>m__CB([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) c, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

