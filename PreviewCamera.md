# [PreviewCamera](https://github.com/cities-skylines/Assembly-CSharp/wiki/PreviewCamera)
**Base Class**: [UnityEngine.MonoBehaviour](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html)  

## Fields
###### public [PreviewCamera.InfoRenderer](https://github.com/cities-skylines/Assembly-CSharp/wiki/PreviewCamera.InfoRenderer) m_InfoRenderer

###### private [UnityEngine.Camera](http://docs.unity3d.com/ScriptReference/Camera.html) m_TargetCamera

###### private [UnityEngine.RenderTexture](http://docs.unity3d.com/ScriptReference/RenderTexture.html) m_RenderTexture

###### public [ColossalFramework.UI.UITextureSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureSprite) m_Preview

###### private [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_PreviewDir

###### private float m_Distance

###### private static int kMultiplier

## Properties
###### public float burnedAmount { get; set; }

###### public bool showGrid { get; set; }

###### public bool alpha { set; }

###### public [ColossalFramework.UI.UITextureSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureSprite) preview { set; }

###### public [UnityEngine.RenderTexture](http://docs.unity3d.com/ScriptReference/RenderTexture.html) targetTexture { get; }

###### public [UnityEngine.GameObject](http://docs.unity3d.com/ScriptReference/GameObject.html) targetMesh { set; }

## Methods
###### public void SetPreview([ColossalFramework.UI.UITextureSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureSprite) sprite, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) size)

###### public void ResetDistance()

###### private void Awake()

###### private void Setup()

###### private void Setup(int width, int height)

###### private void Release()

###### private void OnEnable()

###### private void OnDisable()

###### private void MovingMouse([ColossalFramework.UI.UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [ColossalFramework.UI.UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### public void LateUpdate()

