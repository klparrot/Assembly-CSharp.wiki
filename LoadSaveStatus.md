# public class [LoadSaveStatus](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadSaveStatus)
**Base Class**: [UICustomControl](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UICustomControl)  

## Fields
###### public [UILabel](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UILabel) m_Text

###### public [Transform](http://docs.unity3d.com/ScriptReference/Transform.html) m_Sprite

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

