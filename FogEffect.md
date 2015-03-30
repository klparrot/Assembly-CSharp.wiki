# [FogEffect](https://github.com/cities-skylines/Assembly-CSharp/wiki/FogEffect)
**Base Class**: [UnityEngine.MonoBehaviour](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html)  

## Fields
###### public [UnityEngine.Shader](http://docs.unity3d.com/ScriptReference/Shader.html) m_fogShader

###### public bool m_edgeFog

###### public float m_edgeFogDistance

###### public float m_FogHeight

###### public bool m_UseVolumeFog

###### public [UnityEngine.Texture3D](http://docs.unity3d.com/ScriptReference/Texture3D.html) m_3DNoiseTexture

###### public float m_NoiseGain

###### public float m_NoiseContrast

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) m_3DFogColor

###### public float m_3DFogAmount

###### public float m_3DFogStart

###### public float m_3DFogDistance

###### public float m_3DNoiseStepSize

###### public float m_3DNoiseScale

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) m_PollutionColor

###### public float m_PollutionIntensityWater

###### public float m_PollutionIntensity

###### public float m_WindSpeed

###### public float m_FogPatternChangeSpeed

###### public [UnityEngine.Transform](http://docs.unity3d.com/ScriptReference/Transform.html) m_Sun

###### public [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) m_InscatteringColor

###### public float m_InscateringExponent

###### public float m_InscatteringIntensity

###### public float m_InscatteringStartDistance

###### public float m_InscatteringTransitionSoftness

###### private [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_fogMaterial

###### private int ID_FrustumCornersWS

###### private int ID_CameraWS

###### private int ID_FogParams

###### private int ID_3DNoiseTex

###### private int ID_3DFogColor

###### private int ID_Speed

###### private int ID_NoiseGainConstrastStepScale

###### private int ID_InscatteringColor

###### private int ID_InscatteringParams

###### private int ID_SunDirection

###### private int ID_PollutionColor

###### private int ID_PollutionParams

###### private float m_LastSimTime

###### private [UnityEngine.Vector4](http://docs.unity3d.com/ScriptReference/Vector4.html) m_SpeedOffset

## Methods
###### private void OnEnable()

###### private void OnDisable()

###### private void ToggleVolumeFogPermutation(bool enable)

###### private void OnRenderImage([UnityEngine.RenderTexture](http://docs.unity3d.com/ScriptReference/RenderTexture.html) source, [UnityEngine.RenderTexture](http://docs.unity3d.com/ScriptReference/RenderTexture.html) destination)

