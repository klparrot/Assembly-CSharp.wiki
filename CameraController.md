# public class [CameraController](https://github.com/cities-skylines/Assembly-CSharp/wiki/CameraController)
**Base Class**: [MonoBehaviour](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html)  

## Fields
###### public [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_GamepadAngleVelocityScalar

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_GamepadMotionZoomScalar

###### public float m_minDistance

###### public float m_maxDistance

###### public float m_maxTiltDistance

###### public float m_minShadowDistance

###### public float m_maxShadowDistance

###### public bool m_freeCamera

###### public bool m_unlimitedCamera

###### public bool m_analogController

###### public float m_defaultInertia

###### public float m_freeCameraInertia

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_targetPosition

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_currentPosition

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_originalPosition

###### public float m_targetSize

###### public float m_currentSize

###### private float m_originalSize

###### public [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_targetAngle

###### public [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_currentAngle

###### private [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_originalAngle

###### public float m_targetHeight

###### public float m_currentHeight

###### private float m_originalHeight

###### public [ColorCorrectionLut](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.ColorCorrectionLut) m_MainLUT

###### public [MonoBehaviour[]](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html) m_NormalPostChain

###### public [MonoBehaviour[]](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html) m_InfoPostChain

###### public float m_MaxTiltShiftDistance

###### public float m_MaxTiltShiftArea

###### public float m_MinTiltShiftArea

###### public float m_FilmGrainAmountMax

###### public float m_FilmGrainAmountMin

###### public float m_FilmGrainMiddleMax

###### public float m_FilmGrainMiddleMin

###### private float m_DefaultMaxBlurSize

###### private [TiltShiftEffect](https://github.com/cities-skylines/Assembly-CSharp/wiki/TiltShiftEffect) m_TiltShift

###### private [FilmGrainEffect](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.FilmGrainEffect) m_FilmGrain

###### private [SMAA](https://github.com/cities-skylines/Assembly-CSharp/wiki/SMAA) m_SMAA

###### private [Light](http://docs.unity3d.com/ScriptReference/Light.html) m_Mainlight

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_velocity

###### private [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_angleVelocity

###### private float m_zoomVelocity

###### private bool m_overrideMode

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_overridePos

###### private [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_overrideAngle

###### private float m_overrideZoom

###### private float m_overrideTimer

###### private [Camera](http://docs.unity3d.com/ScriptReference/Camera.html) m_camera

###### private bool m_cachedFreeCamera

###### private float m_originalNearPlane

###### private float m_originalFarPlane

###### private [ViewMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/CameraController.ViewMode) m_viewmode

###### private [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) m_targetInstance

###### private [Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) m_previousTargetRotation

###### private [Quaternion](http://docs.unity3d.com/ScriptReference/Quaternion.html) m_currentTargetRotation

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_assignedTargetPosition

###### private [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_previousAngleOffset

###### private float m_targetTimer

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_cachedPosition

###### private [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) m_cachedAngle

###### private float m_cachedSize

###### private float m_cachedHeight

###### private [SavedBool](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedBool) m_edgeScrolling

###### private [SavedBool](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedBool) m_mouseWheelZoom

###### private [SavedFloat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_mouseSensitivity

###### private [SavedFloat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_edgeScrollSensitivity

###### private [SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_cameraMoveLeft

###### private [SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_cameraMoveRight

###### private [SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_cameraMoveForward

###### private [SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_cameraMoveBackward

###### private [SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_cameraMouseRotate

###### private [SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_cameraRotateLeft

###### private [SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_cameraRotateRight

###### private [SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_cameraRotateUp

###### private [SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_cameraRotateDown

###### private [SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_cameraZoomCloser

###### private [SavedInputKey](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInputKey) m_cameraZoomAway

###### private [SavedFloat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_TiltShiftAmount

###### private [SavedFloat](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedFloat) m_FilmGrainAmount

###### private [SavedInt](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInt) m_Antialiasing

###### private [SavedInt](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInt) m_ShadowsDistance

###### private [SavedInt](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.SavedInt) m_ShadowsQuality

## Properties
###### public bool isTiltShiftDisabled { get; }

###### public bool isFilmGrainDisabled { get; }

###### private [Light](http://docs.unity3d.com/ScriptReference/Light.html) mainLight { get; }

## Methods
###### private void Awake()

###### private void OnDestroy()

###### public void SetViewMode([ViewMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/CameraController.ViewMode) viewmode)

###### public void SetOverrideModeOn([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) angle, float zoom)

###### public void SetOverrideModeOff()

###### public void Reset([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) startOffset)

###### public void ClearTarget()

###### public void SetTarget([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, bool zoomIn)

###### public void ChangeTarget([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) oldID, [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) newID)

###### public [InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) GetTarget()

###### public bool HasTarget([InstanceID](https://github.com/cities-skylines/Assembly-CSharp/wiki/InstanceID) id)

###### private bool FollowTarget(bool zoomIn)

###### private void HandleMouseEvents(float multiplier)

###### private void HandleScrollWheelEvent(float multiplier)

###### private void HandleKeyEvents(float multiplier)

###### private void LateUpdate()

###### private void UpdateFreeCamera()

###### private void UpdateTargetPosition()

###### private void UpdateCurrentPosition()

###### private void UpdateTransform()

###### private float CalculateCameraHeightOffset([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) worldPos, float distance)

###### private [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) ClampCameraPosition([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position)

###### public bool DiscardEvents()

