# [LoadSaveStatus](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadSaveStatus)
**Base Class**: [ColossalFramework.UI.UICustomControl](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UICustomControl)  

## Fields
###### public [ColossalFramework.UI.UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_Text

###### public [UnityEngine.Transform](http://docs.unity3d.com/ScriptReference/Transform.html) m_Sprite

###### public float m_RotationSpeed

###### private [AsyncTaskBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/AsyncTaskBase) m_ActiveTask

###### private static [AsyncTaskBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/AsyncTaskBase) sActiveTask

###### private static [LoadSaveStatus](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadSaveStatus) sInstance

## Properties
###### public static [AsyncTaskBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/AsyncTaskBase) activeTask { get; set; }

###### private [AsyncTaskBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/AsyncTaskBase) internalActiveTask { get; set; }

## Methods
###### private void Awake()

###### private void OnEnable()

###### private void OnDisable()

###### private void Update()

###### private void <set_internalActiveTask>m__AF(float val)

###### private void <set_internalActiveTask>m__B0(float val)

###### private void <set_internalActiveTask>m__B1()

