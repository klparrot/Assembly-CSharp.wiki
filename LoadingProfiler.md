# [LoadingProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingProfiler)

## Fields
###### private FastList<[LoadingProfiler.Event](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingProfiler.Event)> m_events

###### private System.Diagnostics.Stopwatch m_stopwatch

###### private static [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) _staticRectTexture1

###### private static [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) _staticRectTexture2

###### private static [UnityEngine.Texture2D](http://docs.unity3d.com/ScriptReference/Texture2D.html) _staticRectTexture3

###### private static [UnityEngine.GUIStyle](http://docs.unity3d.com/ScriptReference/GUIStyle.html) _staticRectStyle1

###### private static [UnityEngine.GUIStyle](http://docs.unity3d.com/ScriptReference/GUIStyle.html) _staticRectStyle2

###### private static [UnityEngine.GUIStyle](http://docs.unity3d.com/ScriptReference/GUIStyle.html) _staticRectStyle3

## Methods
###### public void Reset()

###### public void BeginLoading(string name)

###### public void PauseLoading()

###### public void ContinueLoading()

###### public void EndLoading()

###### public void BeginSerialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s, string name)

###### public void EndSerialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s, string name)

###### public void BeginDeserialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s, string name)

###### public void EndDeserialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s, string name)

###### public void BeginAfterDeserialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s, string name)

###### public void EndAfterDeserialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s, string name)

###### public long GetMaxTime()

###### public string DrawGUI([UnityEngine.Rect](http://docs.unity3d.com/ScriptReference/Rect.html) rect, long maxTime)

