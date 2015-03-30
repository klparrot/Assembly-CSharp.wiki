# [ChirpPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/ChirpPanel)
**Base Class**: [ToolsModifierControl](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolsModifierControl)  

## Fields
###### public [UnityEngine.AudioClip](http://docs.unity3d.com/ScriptReference/AudioClip.html) m_NotificationSound

###### public int m_MessageBufferSize

###### private [ColossalFramework.SavedBool](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedBool) m_AutoExpand

###### private [ColossalFramework.SavedFloat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_ChirperAudioVolume

###### public float m_MessageTimeout

###### public float m_ShowHideTime

###### public [ColossalFramework.EasingType](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.EasingType) m_ShowEasingType

###### public [ColossalFramework.EasingType](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.EasingType) m_HideEasingType

###### private int m_NewMessageCount

###### private [ColossalFramework.UI.UIScrollablePanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIScrollablePanel) m_Container

###### private [ColossalFramework.UI.UIPanel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIPanel) m_Chirps

###### private [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_Counter

###### private [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_DefaultSize

###### private bool m_Showing

###### private float m_Timeout

###### private static string kChirpTemplate

###### private static [ChirpPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/ChirpPanel) sInstance

## Properties
###### public bool isShowing { get; }

###### public static [ChirpPanel](https://github.com/cities-skylines/Assembly-CSharp/wiki/ChirpPanel) instance { get; }

## Methods
###### public void Expand()

###### public void Expand(float timeout)

###### public void Collapse()

###### public void AddMessage([ICities.IChirperMessage](https://github.com/cities-skylines/ICities/wiki/ICities.IChirperMessage) message)

###### public void AddMessage([ICities.IChirperMessage](https://github.com/cities-skylines/ICities/wiki/ICities.IChirperMessage) message, bool show)

###### public void ClearMessages()

###### private System.Collections.Generic.IEnumerator<MessageBase[]> SimulationGetMessages()

###### private System.Collections.IEnumerator SynchronizeMessagesCoroutine()

###### public void SynchronizeMessages()

###### private void Awake()

###### private void OnDestroy()

###### private void OnEnable()

###### private void OnDisable()

###### public void Show(float timeout)

###### public void Hide()

###### public void OnMouseDown([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) component, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### private System.Collections.IEnumerator SimulationDeleteMessage([MessageBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/MessageBase) message)

###### public void OnClick([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### public static float Integrate(float src, float dst, float speed, float time)

###### public static [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) Integrate([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) src, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) dst, float speed, float time)

###### private void Update()

###### public void Toggle()

###### protected void OnTargetClick([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### public void AddEntry([ICities.IChirperMessage](https://github.com/cities-skylines/ICities/wiki/ICities.IChirperMessage) message, bool noAudio)

###### private void <Show>m__6A(float val)

###### private void <Show>m__6B()

###### private void <Hide>m__6C(float val)

###### private void <Hide>m__6D()

###### private void <Hide>m__6E(float val)

###### private void <Hide>m__6F()

###### private void <Show>m__70(float val)

###### private void <Hide>m__71(float val)

###### private void <Hide>m__72()

