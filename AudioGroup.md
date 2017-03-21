# public class [AudioGroup](https://github.com/klparrot/Assembly-CSharp/wiki/AudioGroup)

## Fields
###### private [SavedFloat](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_groupVolume

###### private [AudioPlayer](https://github.com/klparrot/Assembly-CSharp/wiki/AudioManager.AudioPlayer) m_players

###### private [PlayerData[]](https://github.com/klparrot/Assembly-CSharp/wiki/AudioGroup.PlayerData) m_playerData

###### private int m_maxActiveCount

###### private int m_playerDataCount

###### public float m_cachedVolume

###### public float m_totalVolume

## Constructors
###### public AudioGroup(int maxActiveCount, [SavedFloat](https://github.com/klparrot/ColossalManaged/wiki/ColossalFramework.SavedFloat) volume)

## Methods
###### public void Reset()

###### public void AddPlayer([ListenerInfo](https://github.com/klparrot/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo, int playerID, [AudioInfo](https://github.com/klparrot/Assembly-CSharp/wiki/AudioInfo) info, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, float distance, float volume, float pitch)

###### public void AddPlayer(int playerID, [AudioClip](http://docs.unity3d.com/ScriptReference/AudioClip.html) clip, float volume, bool loop)

###### public void AddPlayer(int playerID, [AudioInfo](https://github.com/klparrot/Assembly-CSharp/wiki/AudioInfo) info, float volume)

###### public void UpdatePlayers([ListenerInfo](https://github.com/klparrot/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo, float masterVolume)

