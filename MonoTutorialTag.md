# public abstract class [MonoTutorialTag](https://github.com/cities-skylines/Assembly-CSharp/wiki/MonoTutorialTag)
**Base Class**: MonoBehaviour  
**Implements**: [IUITag](https://github.com/cities-skylines/Assembly-CSharp/wiki/IUITag)  

## Fields
###### public string m_Tag

###### public bool m_LocationLess

###### private static Dictionary\<string, [IUITag](https://github.com/cities-skylines/Assembly-CSharp/wiki/IUITag)\> m_TutorialTags

## Properties
###### public bool isDynamic { get; }

###### public bool isValid { get; }

###### public bool isRelative { get; }

###### public bool locationLess { get; }

###### public string tutorialTag { get; set; }

###### public Vector3 position { get; }

## Constructors
###### static MonoTutorialTag()

## Methods
###### protected void OnEnable()

###### protected void OnDisable()

###### public static [IUITag](https://github.com/cities-skylines/Assembly-CSharp/wiki/IUITag) Find(string tag)

