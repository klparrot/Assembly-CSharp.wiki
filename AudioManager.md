# public class [AudioManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager)
**Base Class**: [SimulationManagerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManagerBase`2)\<[AudioManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager), [AudioProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioProperties)\>  
**Implements**: [IAudibleManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IAudibleManager)  

## Fields
###### public string m_currentMusicFile

###### public string m_previousMusicFile

###### public int m_streamCrossFade

###### public [Transform](http://docs.unity3d.com/ScriptReference/Transform.html) m_sourcePoolRoot

###### public [AudioPlayer](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.AudioPlayer) m_sourcePool

###### private [CameraController](https://github.com/cities-skylines/Assembly-CSharp/wiki/CameraController) m_cameraController

###### private [AudioListener](http://docs.unity3d.com/ScriptReference/AudioListener.html) m_audioListener

###### private [AudioGroup](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioGroup) m_defaultGroup

###### private [AudioGroup](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioGroup) m_ambientGroup

###### private [ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) m_listenerInfo

###### private float[] m_serviceProximity

###### private float[] m_subServiceProximity

###### private [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[SimulationEvent](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.SimulationEvent)\> m_eventBuffer

###### private string m_audioLocation

###### private string[] m_musicFiles

###### private byte[] m_tempBuffer1

###### private byte[] m_tempBuffer2

###### private float[] m_streamBuffer

###### private Stream m_currentMusicStream

###### private Stream m_previousMusicStream

###### private object m_streamLock

###### private Thread m_streamThread

###### private int m_bufferWritePos

###### private int m_bufferReadPos

###### private bool m_terminated

###### private bool m_needMoreData

###### private string m_musicFile

###### private float m_musicVolume

###### private bool m_muteAll

###### private float m_masterVolume

###### private [SavedFloat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_mainAudioVolume

###### private [SavedFloat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_musicAudioVolume

###### private static [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[IAudibleManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IAudibleManager)\> m_audibles

###### public const int STREAM_BUFFER_SIZE = 65536

###### public const int STREAM_BUFFER_LIMIT = 8192

###### public const int BYTES_PER_CHANNEL = 2

## Properties
###### public bool isShowingCredits { get; set; }

###### public [AudioGroup](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioGroup) DefaultGroup { get; }

###### public float MasterVolume { get; }

###### public bool MuteAll { get; set; }

## Constructors
###### static AudioManager()

## Methods
###### protected void Awake()

###### private void OnDestroy()

###### public static void RegisterAudibleManager([IAudibleManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IAudibleManager) manager)

###### public void InitializeProperties([AudioProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioProperties) properties)

###### public void DestroyProperties([AudioProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioProperties) properties)

###### public [AudioPlayer](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.AudioPlayer) ObtainPlayer([AudioInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioInfo) info)

###### public [AudioPlayer](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.AudioPlayer) ObtainPlayer([AudioClip](http://docs.unity3d.com/ScriptReference/AudioClip.html) clip)

###### public void ReleasePlayer([AudioPlayer](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.AudioPlayer) player)

###### public void PlaySound([AudioClip](http://docs.unity3d.com/ScriptReference/AudioClip.html) clip)

###### public void PlaySound([AudioClip](http://docs.unity3d.com/ScriptReference/AudioClip.html) clip, float volume)

###### public void PlaySound([AudioClip](http://docs.unity3d.com/ScriptReference/AudioClip.html) clip, float volume, bool loop)

###### public void PlaySound([AudioInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioInfo) info)

###### public void PlaySound([AudioInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioInfo) info, float volume)

###### private static [Transform](http://docs.unity3d.com/ScriptReference/Transform.html) GetSourcePoolRoot()

###### private void LateUpdate()

###### protected void PlayAudioImpl([ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo)

###### private void UpdateAmbient([ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo, float listenerHeight)

###### private void UpdateMusic([ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo, float listenerHeight)

###### public void AddEvent([AudioGroup](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioGroup) group, [AudioInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioInfo) info, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, float maxDistance, float volume, float pitch)

###### private void FillStreamBuffer()

###### private void FillTempBuffer(Stream stream, byte[] buffer)

###### private void StreamThread()

###### public void ReadStreamBuffer(float[] target, int channels)

###### void IAudibleManager.PlayAudio([ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo)

