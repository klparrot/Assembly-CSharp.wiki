# public class [LoadingProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingProfiler)

## Fields
###### private [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[Event](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingProfiler.Event)\> m_events

###### private Stopwatch m_stopwatch

###### private static [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) _staticRectTexture1

###### private static [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) _staticRectTexture2

###### private static [Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) _staticRectTexture3

###### private static [GUIStyle](http://docs.unity3d.com/ScriptReference/GUIStyle.html) _staticRectStyle1

###### private static [GUIStyle](http://docs.unity3d.com/ScriptReference/GUIStyle.html) _staticRectStyle2

###### private static [GUIStyle](http://docs.unity3d.com/ScriptReference/GUIStyle.html) _staticRectStyle3

## Methods
###### public void Reset()

###### public void BeginLoading(string name)

###### public void PauseLoading()

###### public void ContinueLoading()

###### public void EndLoading()

###### public void BeginSerialize([DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s, string name)

###### public void EndSerialize([DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s, string name)

###### public void BeginDeserialize([DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s, string name)

###### public void EndDeserialize([DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s, string name)

###### public void BeginAfterDeserialize([DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s, string name)

###### public void EndAfterDeserialize([DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s, string name)

###### public long GetMaxTime()

###### public string DrawGUI([Rect](http://docs.unity3d.com/ScriptReference/Rect.html) rect, long maxTime)

