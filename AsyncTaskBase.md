# [AsyncTaskBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/AsyncTaskBase)

## Fields
###### protected string m_Name

###### protected float m_Progress

###### protected int m_ProgressSteps

###### protected float m_CachedStepCount

## Properties
###### public string name { get; }

###### public float progress { get; }

###### public int progressSteps { get; set; }

###### public bool isExecuting { get; }

###### public bool completed { get; }

###### public bool completedOrFailed { get; }

###### public bool failed { get; }

## Methods
###### private System.Collections.IEnumerator WaitCoroutine()

###### public [UnityEngine.Coroutine](http://docs.unity3d.com/ScriptReference/Coroutine.html) WaitTaskCompleted([UnityEngine.MonoBehaviour](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html) waitWithin)

###### public void Execute()

