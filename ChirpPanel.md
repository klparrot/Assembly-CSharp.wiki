# public class [ChirpPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/ChirpPanel)
**Base Class**: [ToolsModifierControl](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolsModifierControl)  

## Fields
###### public [AudioClip](http://docs.unity3d.com/ScriptReference/AudioClip.html) m_NotificationSound

###### public int m_MessageBufferSize

###### private [SavedBool](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedBool) m_AutoExpand

###### private [SavedFloat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_ChirperAudioVolume

###### public float m_MessageTimeout

###### public float m_ShowHideTime

###### public [EasingType](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.EasingType) m_ShowEasingType

###### public [EasingType](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.EasingType) m_HideEasingType

###### private int m_NewMessageCount

###### private [UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_Container

###### private [UIPanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIPanel) m_Chirps

###### private [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_Counter

###### private [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_DefaultSize

###### private bool m_Showing

###### private float m_Timeout

###### private static string kChirpTemplate

###### private static [ChirpPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/ChirpPanel) sInstance

## Properties
###### public bool isShowing { get; }

###### public static [ChirpPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/ChirpPanel) instance { get; }

## Constructors
###### static ChirpPanel()

## Methods
###### public void Expand()

###### public void Expand(float timeout)

###### public void Collapse()

###### public void AddMessage([IChirperMessage](https://github.com/cities-skylines/ICities/wiki/ICities.IChirperMessage) message)

###### public void AddMessage([IChirperMessage](https://github.com/cities-skylines/ICities/wiki/ICities.IChirperMessage) message, bool show)

###### public void ClearMessages()

###### private IEnumerator\<[MessageBase[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageBase)\> SimulationGetMessages()

###### private IEnumerator SynchronizeMessagesCoroutine()

###### public void SynchronizeMessages()

###### private void Awake()

###### private void OnDestroy()

###### private void OnEnable()

###### private void OnDisable()

###### public void Show(float timeout)

###### public void Hide()

###### public void OnMouseDown([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) component, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private IEnumerator SimulationDeleteMessage([MessageBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageBase) message)

###### public void OnClick([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### public static float Integrate(float src, float dst, float speed, float time)

###### public static [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) Integrate([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) src, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) dst, float speed, float time)

###### private void Update()

###### public void Toggle()

###### protected void OnTargetClick([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### public void AddEntry([IChirperMessage](https://github.com/cities-skylines/ICities/wiki/ICities.IChirperMessage) message, bool noAudio)

