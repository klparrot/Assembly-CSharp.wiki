# public class [AudioInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioInfo)
**Base Class**: [ScriptableObject](http://docs.unity3d.com/ScriptReference/ScriptableObject.html)  

## Fields
###### public [AudioClip](http://docs.unity3d.com/ScriptReference/AudioClip.html) m_clip

###### public float m_volume

###### public float m_pitch

###### public float m_fadeLength

###### public bool m_loop

###### public bool m_is3D

###### public bool m_randomTime

###### public [Variation[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioInfo.Variation) m_variations

## Methods
###### public [AudioClip](http://docs.unity3d.com/ScriptReference/AudioClip.html) ObtainClip()

###### public float GetLength()

###### public void ReleaseClip()

###### public [AudioInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/AudioInfo) GetVariation(ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) r)

