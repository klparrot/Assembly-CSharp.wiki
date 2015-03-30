# [OptionsPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/OptionsPanel)
**Base Class**: [MenuPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/MenuPanel)  

## Fields
###### public [UnityEngine.AudioClip](http://docs.unity3d.com/ScriptReference/AudioClip.html) m_VolumeChangedSound

###### public [UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) m_KeyMappingTemplate

###### public [UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) m_SeparatorTemplate

###### private System.Collections.Generic.List<float> m_SupportedAspectRatios

###### private System.Collections.Generic.List<[UnityEngine.Resolution](http://docs.unity3d.com/ScriptReference/Resolution.html)> m_SupportedResolutions

###### private System.Collections.Generic.List<string> m_SupportedResolutionNames

###### private [ColossalFramework.UI.UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_ResolutionDropdown

###### private [ColossalFramework.UI.UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_AspectRatioDropdown

###### private [ColossalFramework.UI.UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_FullscreenDropdown

###### private [ColossalFramework.UI.UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_LanguagesDropdown

###### private [ColossalFramework.UI.UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_ColorCorrectionDropdown

###### private bool m_EnableAudio

###### private [ColossalFramework.SavedInt](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInt) m_ScreenWidth

###### private [ColossalFramework.SavedInt](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInt) m_ScreenHeight

###### private [ColossalFramework.SavedBool](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedBool) m_Fullscreen

###### private [ColossalFramework.SavedBool](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedBool) m_EdgeScrolling

###### private [ColossalFramework.SavedBool](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedBool) m_TutorialMessages

###### private [ColossalFramework.SavedBool](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedBool) m_AutoExpandChirper

###### private [ColossalFramework.SavedFloat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_EdgeScrollSensitivity

###### private [ColossalFramework.SavedFloat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_MouseSensitivity

###### private [ColossalFramework.SavedFloat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_MainAudioVolume

###### private [ColossalFramework.SavedFloat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_MusicAudioVolume

###### private [ColossalFramework.SavedFloat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_AmbientAudioVolume

###### private [ColossalFramework.SavedFloat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_EffectAudioVolume

###### private [ColossalFramework.SavedFloat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_UiAudioVolume

###### private [ColossalFramework.SavedFloat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_ChirperAudioVolume

###### private [ColossalFramework.SavedFloat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_TiltShiftAmount

###### private [ColossalFramework.SavedFloat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_FilmGrainAmount

###### private int m_CachedScreenWidth

###### private int m_CachedScreenHeight

###### private bool m_CachedFullscreen

###### private [ColossalFramework.UI.UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_SharedInputContainer

###### private [ColossalFramework.UI.UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_GameInputContainer

###### private [ColossalFramework.UI.UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_MapEditorInputContainer

###### private [ColossalFramework.UI.UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_DecorationInputContainer

###### private [ColossalFramework.SavedString](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedString) m_LocaleID

###### private [ColossalFramework.SavedInt](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInt) m_ShadowsQuality

###### private [ColossalFramework.SavedInt](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInt) m_ShadowsDistance

###### private [ColossalFramework.SavedInt](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInt) m_TexturesQuality

###### private [ColossalFramework.SavedInt](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInt) m_Antialiasing

###### private [ColossalFramework.SavedInt](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInt) m_AnisotropicFiltering

###### private [ColossalFramework.SavedInt](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInt) m_LevelOfDetail

###### private [ColossalFramework.UI.UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_ShadowsQualityDropdown

###### private [ColossalFramework.UI.UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_TexturesQualityDropdown

###### private [ColossalFramework.UI.UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_TexturesAnisotropicDropdown

###### private [ColossalFramework.UI.UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_AntialiasingDropdown

###### private [ColossalFramework.UI.UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_ShadowsDistanceDropdown

###### private [ColossalFramework.UI.UIDropDown](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIDropDown) m_LevelOfDetailDropdown

###### private [ColossalFramework.SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_EditingBinding

###### private string m_EditingBindingCategory

###### private static string kResolutionWidth

###### private static string kResolutionHeight

###### private static string kIsFullScreen

###### private static float[] kAvailableAspectRatios

###### private static string[] kAvailableAspectRatioNames

###### private static bool[] kAvailableDisplayModes

###### private static string[] kAvailableDisplayModeNames

###### private static float RESOLUTION_TRESHOLD

###### private static [ColossalFramework.UI.UIView.ModalPoppedReturnCallback](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIView.ModalPoppedReturnCallback) <>f__am$cache3A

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

###### private void OnLevelLoaded([SimulationManager.UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### private void OnLevelUnloaded()

###### private void UpdateTextureQuality()

###### private void UpdateShadowsQuality()

###### private void UpdateTextureAniso()

###### private void UpdateLevelOfDetail()

###### private void InitializeQualityOptions()

###### private void RefreshQualityOptions()

###### private [ColossalFramework.InputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.InputKey) GetDefaultEntry(string entryName)

###### private bool IsModifierKey([UnityEngine.KeyCode](http://docs.unity3d.com/ScriptReference/KeyCode.html) code)

###### private bool IsAlreadyBound([ColossalFramework.SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) target, [ColossalFramework.InputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.InputKey) inputKey, string category, out System.Collections.Generic.List<[ColossalFramework.SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey)> currentAssigned)

###### private void OnBindingKeyDown([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIKeyEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

###### private [UnityEngine.KeyCode](http://docs.unity3d.com/ScriptReference/KeyCode.html) ButtonToKeycode([ColossalFramework.UI.UIMouseButton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseButton) button)

###### private void OnBindingMouseDown([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private void CreateBindableInputs([ColossalFramework.UI.UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) panel, string category)

###### private void RefreshBindableInputs([ColossalFramework.UI.UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) panel)

###### private void CacheScreenResolution()

###### private void OnVisibilityChanged([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, bool visible)

###### private void Update()

###### private void RefreshKeyMapping([ColossalFramework.UI.UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) panel)

###### private void OnScreenResolutionChanged()

###### private int FindCurrentAspectRatio()

###### private int FindCurrentResolution()

###### private bool MatchAspectRatio(int width, int height, float aspect)

###### private void InitAspectRatios()

###### private void InitResolutions()

###### private void InitDisplayModes()

###### private void OnChangedLanguage([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int sel)

###### private void OnChangedColorCorrection([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int sel)

###### private void OnChangeAspectRatio([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int sel)

###### public void OnClearMonumentUnlock()

###### public void OnClearConfiguration()

###### public void OnLogout()

###### public void OnApplyGraphics()

###### private void SetSavedResolutionSettings(int width, int height, bool fullscreen)

###### public void OnKeyDown([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIKeyEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIKeyEventParameter) p)

###### protected void Initialize()

###### private void RefreshColorCorrectionLUTs()

###### private void <InitializeQualityOptions>m__BE([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) c, int i)

###### private void <InitializeQualityOptions>m__BF([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) c, int i)

###### private void <InitializeQualityOptions>m__C0([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) c, int i)

###### private void <InitializeQualityOptions>m__C1([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) c, int i)

###### private void <InitializeQualityOptions>m__C2([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) c, int i)

###### private void <InitializeQualityOptions>m__C3([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) c, int i)

###### private static void <OnClearConfiguration>m__C6([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, int ret)

