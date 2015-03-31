# public class [InfoManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager)
**Base Class**: [SimulationManagerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManagerBase`2)\<[InfoManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager), [InfoProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoProperties)\>  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### private [InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) m_currentMode

###### private [SubInfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.SubInfoMode) m_currentSubMode

###### private [Color](http://docs.unity3d.com/ScriptReference/Color.html) m_wasLightColor

###### private float m_wasLightIntensity

###### private [Light](http://docs.unity3d.com/ScriptReference/Light.html) m_mainLight

###### private [CameraController](https://github.com/cities-skylines/Assembly-CSharp/wiki/CameraController) m_cameraController

###### private uint m_visitedInfoViews

###### private uint m_gameInfoViews

## Properties
###### public [InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) CurrentMode { get; }

###### public [SubInfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.SubInfoMode) CurrentSubMode { get; }

## Methods
###### public void SetCurrentMode([InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) mode, [SubInfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.SubInfoMode) subMode)

###### protected void Awake()

###### private void OnDestroy()

###### public void InitializeProperties([InfoProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoProperties) properties)

###### public void DestroyProperties([InfoProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoProperties) properties)

###### private void OnLevelLoaded([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### private void ToggleModeUI([InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) mode)

###### private void SetMode([InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) mode, [SubInfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.SubInfoMode) subMode)

###### public void UpdateData([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### public void GetData([FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)\> data)

###### string ISimulationManager.GetName()

###### [ThreadProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadProfiler) ISimulationManager.GetSimulationProfiler()

###### void ISimulationManager.SimulationStep(int subStep)

