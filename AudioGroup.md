# [AudioGroup](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioGroup)

## Fields
###### private [ColossalFramework.SavedFloat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_groupVolume

###### private [AudioManager.AudioPlayer](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.AudioPlayer) m_players

###### private AudioGroup.PlayerData[] m_playerData

###### private int m_maxActiveCount

###### private int m_playerDataCount

###### public float m_cachedVolume

###### public float m_totalVolume

## Methods
###### public void Reset()

###### public void AddPlayer([AudioManager.ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo, int playerID, [AudioInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioInfo) info, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) velocity, float distance, float volume, float pitch)

###### public void AddPlayer(int playerID, [UnityEngine.AudioClip](http://docs.unity3d.com/ScriptReference/AudioClip.html) clip, float volume, bool loop)

###### public void AddPlayer(int playerID, [AudioInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioInfo) info, float volume)

###### public void UpdatePlayers([AudioManager.ListenerInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioManager.ListenerInfo) listenerInfo, float masterVolume)

