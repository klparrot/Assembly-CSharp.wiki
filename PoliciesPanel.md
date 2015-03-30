# [PoliciesPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/PoliciesPanel)
**Base Class**: [ToolsModifierControl](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolsModifierControl)  

## Fields
###### private bool m_Unset

###### private byte m_District

###### private [ColossalFramework.UI.UITabstrip](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITabstrip) m_Tabstrip

###### public [UnityEngine.AudioClip](http://docs.unity3d.com/ScriptReference/AudioClip.html) m_SwooshInSound

###### public [UnityEngine.AudioClip](http://docs.unity3d.com/ScriptReference/AudioClip.html) m_SwooshOutSound

###### public [PoliciesPanel.DockingPosition](https://github.com/cities-skylines/Assembly-CSharp/wiki/PoliciesPanel.DockingPosition) m_DockingPosition

###### public float m_SafeMargin

###### public float m_ShowHideTime

###### public [ColossalFramework.EasingType](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.EasingType) m_ShowEasingType

###### public [ColossalFramework.EasingType](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.EasingType) m_HideEasingType

###### public float m_DistrictChangeBlinkingSpeed

###### public float m_DistrictCityChangeTransitionSpeed

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_DistrictChangeColor

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_DistrictColor

###### public [UnityEngine.Color32](http://docs.unity3d.com/ScriptReference/Color32.html) m_CityColor

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_Caption

###### private bool m_Initialized

###### private [ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) m_CloseButton

###### private [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_SavePosition

###### private bool m_EnableAudio

###### private int m_ObjectIndex

###### private [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_DefaultTooltip

###### private [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_PoliciesTooltip

###### private static string kPolicyTemplate

## Properties
###### private [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) defaultTooltip { get; }

###### private [ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) policiesTooltip { get; }

###### public byte targetDistrict { get; }

###### public bool isVisible { get; }

## Methods
###### private void Awake()

###### private void Start()

###### private void OnEnable()

###### private void OnDisable()

###### private void OnLevelLoaded([SimulationManager.UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### private void OnLevelUnloaded()

###### public void SetParentButton([ColossalFramework.UI.UIButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIButton) button)

###### private void RefreshPanel()

###### private void UpdateColor(bool isDistrict, bool wasDistrict)

###### public void Set(byte district)

###### void Show(byte district)

###### void Hide()

###### public void OnCloseButton()

###### private string GetUnlockText([DistrictPolicies.Types](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Types) policyType)

###### private string GetUnlockText([DistrictPolicies.Policies](https://github.com/cities-skylines/Assembly-CSharp/wiki/DistrictPolicies.Policies) policy)

###### private void SpawnPolicyEntry([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) container, string name, string unlockText, bool isEnabled)

###### private void <UpdateColor>m__7D(float val)

###### private void <UpdateColor>m__7E()

###### private void <Show>m__80(float val)

###### private void <Hide>m__81(float val)

###### private void <Hide>m__82()

###### private void <SpawnPolicyEntry>m__83([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) sender, [ColossalFramework.UI.UITooltipEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITooltipEventParameter) p)

###### private void <UpdateColor>m__84(float val)

