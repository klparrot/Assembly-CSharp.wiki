# public class [TutorialUITag](https://github.com/cities-skylines/Assembly-CSharp/wiki/TutorialUITag)
**Base Class**: [MonoTutorialTag](https://github.com/cities-skylines/Assembly-CSharp/wiki/MonoTutorialTag)  
**Implements**: [IUITag](https://github.com/cities-skylines/Assembly-CSharp/wiki/IUITag)  

## Fields
###### public [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_ParentOverride

###### private [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) m_Target

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_LastKnowPosition

###### private const float kEpsilon = 0,001

## Properties
###### public bool isDynamic { get; }

###### public [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) finalTarget { get; }

###### public [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) target { get; }

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position { get; }

## Methods
###### private bool IsEqual(float a, float b)

###### private bool IsNotEqual(float a, float b)

###### private bool LesserThan(float a, float b)

###### private bool GreaterThan(float a, float b)

###### private bool IsClipped([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) next, [UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) parent, out [ClipDirection](https://github.com/cities-skylines/Assembly-CSharp/wiki/TutorialUITag.ClipDirection) dir)

###### protected void OnEnable()

