# public class [PreviewCamera](https://github.com/cities-skylines/Assembly-CSharp/wiki/PreviewCamera)
**Base Class**: MonoBehaviour  

## Fields
###### public [InfoRenderer](https://github.com/cities-skylines/Assembly-CSharp/wiki/PreviewCamera.InfoRenderer) m_InfoRenderer

###### private Camera m_TargetCamera

###### private RenderTexture m_RenderTexture

###### public [UITextureSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureSprite) m_Preview

###### private Vector2 m_PreviewDir

###### private float m_Distance

###### private static int kMultiplier

## Properties
###### public float burnedAmount { get; set; }

###### public bool showGrid { get; set; }

###### public bool alpha { set; }

###### public [UITextureSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureSprite) preview { set; }

###### public RenderTexture targetTexture { get; }

###### public GameObject targetMesh { set; }

## Constructors
###### static PreviewCamera()

## Methods
###### public void SetPreview([UITextureSprite](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UITextureSprite) sprite, Vector2 size)

###### public void ResetDistance()

###### private void Awake()

###### private void Setup()

###### private void Setup(int width, int height)

###### private void Release()

###### private void OnEnable()

###### private void OnDisable()

###### private void MovingMouse([UIComponent](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIComponent) comp, [UIMouseEventParameter](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.UI.UIMouseEventParameter) p)

###### public void LateUpdate()

