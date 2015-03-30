# [OptionsPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/OptionsPanel)
**Base Class**: [MenuPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/MenuPanel)  

## Fields
###### public AudioClip m_VolumeChangedSound

###### public GameObject m_KeyMappingTemplate

###### public GameObject m_SeparatorTemplate

###### private List\<float\> m_SupportedAspectRatios

###### private List\<Resolution\> m_SupportedResolutions

###### private List\<string\> m_SupportedResolutionNames

###### private [UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_ResolutionDropdown

###### private [UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_AspectRatioDropdown

###### private [UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_FullscreenDropdown

###### private [UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_LanguagesDropdown

###### private [UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_ColorCorrectionDropdown

###### private bool m_EnableAudio

###### private [SavedInt](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInt) m_ScreenWidth

###### private [SavedInt](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInt) m_ScreenHeight

###### private [SavedBool](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedBool) m_Fullscreen

###### private [SavedBool](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedBool) m_EdgeScrolling

###### private [SavedBool](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedBool) m_TutorialMessages

###### private [SavedBool](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedBool) m_AutoExpandChirper

###### private [SavedFloat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_EdgeScrollSensitivity

###### private [SavedFloat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_MouseSensitivity

###### private [SavedFloat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_MainAudioVolume

###### private [SavedFloat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_MusicAudioVolume

###### private [SavedFloat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_AmbientAudioVolume

###### private [SavedFloat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_EffectAudioVolume

###### private [SavedFloat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_UiAudioVolume

###### private [SavedFloat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_ChirperAudioVolume

###### private [SavedFloat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_TiltShiftAmount

###### private [SavedFloat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_FilmGrainAmount

###### private int m_CachedScreenWidth

###### private int m_CachedScreenHeight

###### private bool m_CachedFullscreen

###### private [UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_SharedInputContainer

###### private [UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_GameInputContainer

###### private [UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_MapEditorInputContainer

###### private [UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_DecorationInputContainer

###### private [SavedString](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedString) m_LocaleID

###### private [SavedInt](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInt) m_ShadowsQuality

###### private [SavedInt](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInt) m_ShadowsDistance

###### private [SavedInt](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInt) m_TexturesQuality

###### private [SavedInt](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInt) m_Antialiasing

###### private [SavedInt](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInt) m_AnisotropicFiltering

###### private [SavedInt](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInt) m_LevelOfDetail

###### private [UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_ShadowsQualityDropdown

###### private [UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_TexturesQualityDropdown

###### private [UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_TexturesAnisotropicDropdown

###### private [UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_AntialiasingDropdown

###### private [UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_ShadowsDistanceDropdown

###### private [UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_LevelOfDetailDropdown

###### private [SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_EditingBinding

###### private string m_EditingBindingCategory

###### private static string kResolutionWidth

###### private static string kResolutionHeight

###### private static string kIsFullScreen

###### private static float[] kAvailableAspectRatios

###### private static string[] kAvailableAspectRatioNames

###### private static bool[] kAvailableDisplayModes

###### private static string[] kAvailableDisplayModeNames

###### private static float RESOLUTION_TRESHOLD

###### private static [ModalPoppedReturnCallback](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIView.ModalPoppedReturnCallback) <>f__am$cache3A

## Properties
###### public bool edgeScrolling { get; set; }

###### public bool tutorialMessages { get; set; }

###### public bool autoExpandChirper { get; set; }

###### public float mouseSensitivity { get; set; }

###### public float edgeScrollSensitivity { get; set; }

###### public float mainAudioVolume { get; set; }

###### public float effectAudioVolume { get; set; }

###### public float uiAudioVolume { get; set; }

###### public float chirperAudioVolume { get; set; }

###### public float ambientAudioVolume { get; set; }

###### public float tiltShiftAmount { get; set; }

###### public float filmGrainAmount { get; set; }

###### public float musicAudioVolume { get; set; }

## Methods
###### protected void Awake()

###### private void OnPdxAccountChange()

###### private void OnLocaleChanged()

###### private void OnEnable()

###### private void OnDisable()

###### private void OnLevelLoaded([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### private void OnLevelUnloaded()

###### private void UpdateTextureQuality()

###### private void UpdateShadowsQuality()

###### private void UpdateTextureAniso()

###### private void UpdateLevelOfDetail()

###### private void InitializeQualityOptions()

###### private void RefreshQualityOptions()

###### private [InputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.InputKey) GetDefaultEntry(string entryName)

###### private bool IsModifierKey(KeyCode code)

###### private bool IsAlreadyBound([SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) target, [InputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.InputKey) inputKey, string category, out List\<[SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey)\> currentAssigned)

###### private void OnBindingKeyDown([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIKeyEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

###### private KeyCode ButtonToKeycode([UIMouseButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseButton) button)

###### private void OnBindingMouseDown([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void CreateBindableInputs([UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) panel, string category)

###### private void RefreshBindableInputs([UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) panel)

###### private void CacheScreenResolution()

###### private void OnVisibilityChanged([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### private void Update()

###### private void RefreshKeyMapping([UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) panel)

###### private void OnScreenResolutionChanged()

###### private int FindCurrentAspectRatio()

###### private int FindCurrentResolution()

###### private bool MatchAspectRatio(int width, int height, float aspect)

###### private void InitAspectRatios()

###### private void InitResolutions()

###### private void InitDisplayModes()

###### private void OnChangedLanguage([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int sel)

###### private void OnChangedColorCorrection([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int sel)

###### private void OnChangeAspectRatio([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int sel)

###### public void OnClearMonumentUnlock()

###### public void OnClearConfiguration()

###### public void OnLogout()

###### public void OnApplyGraphics()

###### private void SetSavedResolutionSettings(int width, int height, bool fullscreen)

###### public void OnKeyDown([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIKeyEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

###### protected void Initialize()

###### private void RefreshColorCorrectionLUTs()

###### private void <InitializeQualityOptions>m__BE([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) c, int i)

###### private void <InitializeQualityOptions>m__BF([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) c, int i)

###### private void <InitializeQualityOptions>m__C0([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) c, int i)

###### private void <InitializeQualityOptions>m__C1([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) c, int i)

###### private void <InitializeQualityOptions>m__C2([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) c, int i)

###### private void <InitializeQualityOptions>m__C3([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) c, int i)

###### private static void <OnClearConfiguration>m__C6([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int ret)

