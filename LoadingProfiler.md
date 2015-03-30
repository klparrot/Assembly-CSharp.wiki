# public class [LoadingProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingProfiler)

## Fields
###### private FastList\<[Event](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingProfiler.Event)\> m_events

###### private Stopwatch m_stopwatch

###### private static Texture2D _staticRectTexture1

###### private static Texture2D _staticRectTexture2

###### private static Texture2D _staticRectTexture3

###### private static GUIStyle _staticRectStyle1

###### private static GUIStyle _staticRectStyle2

###### private static GUIStyle _staticRectStyle3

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

###### public string DrawGUI(Rect rect, long maxTime)

