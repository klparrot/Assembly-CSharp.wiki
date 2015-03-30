# [InfoManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager)
**Base Class**: SimulationManagerBase<[InfoManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager), [InfoProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoProperties)>  
**Implements**: [ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)  

## Fields
###### private [InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) m_currentMode

###### private [InfoManager.SubInfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.SubInfoMode) m_currentSubMode

###### private [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) m_wasLightColor

###### private float m_wasLightIntensity

###### private [UnityEngine.Light](http://docs.unity3d.com/ScriptReference/Light.html) m_mainLight

###### private [CameraController](https://github.com/cities-skylines/Assembly-CSharp/wiki/CameraController) m_cameraController

###### private uint m_visitedInfoViews

###### private uint m_gameInfoViews

## Properties
###### public [InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) CurrentMode { get; }

###### public [InfoManager.SubInfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.SubInfoMode) CurrentSubMode { get; }

## Methods
###### public void SetCurrentMode([InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) mode, [InfoManager.SubInfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.SubInfoMode) subMode)

###### protected void Awake()

###### private void OnDestroy()

###### public void InitializeProperties([InfoProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoProperties) properties)

###### public void DestroyProperties([InfoProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoProperties) properties)

###### private void OnLevelLoaded([SimulationManager.UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### private void ToggleModeUI([InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) mode)

###### private void SetMode([InfoManager.InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) mode, [InfoManager.SubInfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.SubInfoMode) subMode)

###### public void UpdateData([SimulationManager.UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### public void GetData(FastList<[ColossalFramework.IO.IDataContainer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.IDataContainer)> data)

###### string ISimulationManager.GetName()

###### [ThreadProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadProfiler) ISimulationManager.GetSimulationProfiler()

###### void ISimulationManager.SimulationStep(int subStep)

