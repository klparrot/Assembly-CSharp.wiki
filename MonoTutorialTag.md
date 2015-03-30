# [MonoTutorialTag](https://github.com/cities-skylines/Assembly-CSharp/wiki/MonoTutorialTag)
**Base Class**: [UnityEngine.MonoBehaviour](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html)  
**Implements**: [IUITag](https://github.com/cities-skylines/Assembly-CSharp/wiki/IUITag)  

## Fields
###### public string m_Tag

###### public bool m_LocationLess

###### private static System.Collections.Generic.Dictionary<string, [IUITag](https://github.com/cities-skylines/Assembly-CSharp/wiki/IUITag)> m_TutorialTags

## Properties
###### public bool isDynamic { get; }

###### public bool isValid { get; }

###### public bool isRelative { get; }

###### public bool locationLess { get; }

###### public string tutorialTag { get; set; }

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position { get; }

## Methods
###### protected void OnEnable()

###### protected void OnDisable()

###### public static [IUITag](https://github.com/cities-skylines/Assembly-CSharp/wiki/IUITag) Find(string tag)

