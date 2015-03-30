# [LoadingAnimation](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingAnimation)
**Base Class**: [UnityEngine.MonoBehaviour](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html)  

## Fields
###### public float m_rotationSpeed

###### public float m_animationScale

###### private [UnityEngine.Camera](http://docs.unity3d.com/ScriptReference/Camera.html) m_camera

###### private float m_timer

###### private bool m_animationLoaded

###### private float m_animationAlpha

###### private [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_animationMesh

###### private [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_animationMaterial

###### private [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_barBGMaterial

###### private [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_barFGMaterial

###### private bool m_imageLoaded

###### private bool m_imageShowAnimation

###### private float m_imageScale

###### private float m_imageAlpha

###### private [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_imageMesh

###### private [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_imageMaterial

###### private bool m_imageLoaded2

###### private bool m_imageShowAnimation2

###### private float m_imageScale2

###### private [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_imageMesh2

###### private [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_imageMaterial2

###### private bool m_fadeAway

###### private bool m_fadeImage

###### private bool m_skipped

###### private float m_totalAlpha

###### private [ColossalFramework.UI.UIFont](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIFont) m_font

###### private [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) m_textColor

###### private float m_textSize

###### private string m_title

###### private string m_text

###### private [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_textMesh

###### private bool m_textLoaded

###### private float m_textAlpha

###### private [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_textMaterial

###### private float m_progress

###### private float m_targetProgress

## Properties
###### public bool AnimationLoaded { get; }

###### public bool AnimationSkipped { get; }

###### public float LoadingProgress { set; }

## Methods
###### public void SetData([UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) mesh, [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) material, [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) barBG, [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) barFG)

###### public void SetImage([UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) mesh, [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) material, float scale, bool showAnimation)

###### public void SetText([ColossalFramework.UI.UIFont](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIFont) font, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color, float size, string title, string text)

###### public void FadeImage()

###### public void Complete()

###### private void Awake()

###### private void OnDestroy()

###### private void OnEnable()

###### private void OnDisable()

###### private void OnGUI()

###### private void RequestCharacterInfo()

###### private void FontTextureRebuilt([UnityEngine.Font](http://docs.unity3d.com/ScriptReference/Font.html) font)

###### private void GenerateTextMesh()

###### private void Update()

###### private void OnPostRender()

