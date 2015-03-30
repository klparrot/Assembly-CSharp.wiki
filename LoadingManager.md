# [LoadingManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingManager)
**Base Class**: ColossalFramework.Singleton<[LoadingManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingManager)>  

## Fields
###### public bool m_currentlyLoading

###### public bool m_renderDataReady

###### public bool m_metaDataLoaded

###### public bool m_simulationDataLoaded

###### public bool m_loadingComplete

###### public bool m_essentialScenesLoaded

###### public bool m_applicationQuitting

###### public string m_loadedEnvironment

###### public [LoadingProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingProfiler) m_loadingProfilerMain

###### public [LoadingProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingProfiler) m_loadingProfilerSimulation

###### public [LoadingProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingProfiler) m_loadingProfilerScenes

###### public string m_brokenAssets

###### public bool m_unlockDlcAssets

###### public bool m_ignoreDlcAssets

###### private object m_loadingLock

###### private bool m_terminated

###### private bool m_hasQueuedActions

###### private float m_sceneProgress

###### private float m_simulationProgress

###### private System.Collections.Generic.Queue<System.Collections.IEnumerator> m_mainThreadQueue

###### private System.Diagnostics.Stopwatch m_stopWatch

###### private [LoadingAnimation](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingAnimation) m_loadingAnimation

###### public [LoadingProfilerUI](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingProfilerUI) m_loadingProfilerUI

###### public [LoadingWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingWrapper) m_LoadingWrapper

###### private [LoadingManager.IntroLoadedHandler](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingManager.IntroLoadedHandler) m_introLoaded

###### private [LoadingManager.LevelLoadedHandler](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingManager.LevelLoadedHandler) m_levelLoaded

###### private [LoadingManager.LevelUnloadedHandler](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingManager.LevelUnloadedHandler) m_levelUnloaded

###### private [LoadingManager.LevelPreLoadedHandler](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingManager.LevelPreLoadedHandler) m_levelPreLoaded

###### private [LoadingManager.LevelPreUnloadedHandler](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingManager.LevelPreUnloadedHandler) m_levelPreUnloaded

## Properties
###### public [LoadingAnimation](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingAnimation) LoadingAnimationComponent { get; }

## Methods
###### public void add_m_introLoaded([LoadingManager.IntroLoadedHandler](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingManager.IntroLoadedHandler) value)

###### public void remove_m_introLoaded([LoadingManager.IntroLoadedHandler](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingManager.IntroLoadedHandler) value)

###### public void add_m_levelLoaded([LoadingManager.LevelLoadedHandler](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingManager.LevelLoadedHandler) value)

###### public void remove_m_levelLoaded([LoadingManager.LevelLoadedHandler](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingManager.LevelLoadedHandler) value)

###### public void add_m_levelUnloaded([LoadingManager.LevelUnloadedHandler](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingManager.LevelUnloadedHandler) value)

###### public void remove_m_levelUnloaded([LoadingManager.LevelUnloadedHandler](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingManager.LevelUnloadedHandler) value)

###### public void add_m_levelPreLoaded([LoadingManager.LevelPreLoadedHandler](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingManager.LevelPreLoadedHandler) value)

###### public void remove_m_levelPreLoaded([LoadingManager.LevelPreLoadedHandler](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingManager.LevelPreLoadedHandler) value)

###### public void add_m_levelPreUnloaded([LoadingManager.LevelPreUnloadedHandler](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingManager.LevelPreUnloadedHandler) value)

###### public void remove_m_levelPreUnloaded([LoadingManager.LevelPreUnloadedHandler](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingManager.LevelPreUnloadedHandler) value)

###### private void Awake()

###### private void OnDestroy()

###### private void CreateRelay()

###### private void ReleaseRelay()

###### private void OnApplicationQuit()

###### private void Update()

###### public void SetSceneProgress(float progress)

###### public [UnityEngine.Coroutine](http://docs.unity3d.com/ScriptReference/Coroutine.html) LoadIntro()

###### public [UnityEngine.Coroutine](http://docs.unity3d.com/ScriptReference/Coroutine.html) LoadLevel([ColossalFramework.Packaging.Package.Asset](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package.Asset) asset, string playerScene, string uiScene)

###### public [UnityEngine.Coroutine](http://docs.unity3d.com/ScriptReference/Coroutine.html) LoadLevel(string filename, string playerScene, string uiScene)

###### public [UnityEngine.Coroutine](http://docs.unity3d.com/ScriptReference/Coroutine.html) LoadLevel(string filename, string playerScene, string uiScene, [SimulationMetaData](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationMetaData) ngs)

###### public [UnityEngine.Coroutine](http://docs.unity3d.com/ScriptReference/Coroutine.html) LoadLevel([ColossalFramework.Packaging.Package.Asset](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package.Asset) asset, string playerScene, string uiScene, [SimulationMetaData](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationMetaData) ngs)

###### public [UnityEngine.Coroutine](http://docs.unity3d.com/ScriptReference/Coroutine.html) SaveLevel(string filename)

###### public [UnityEngine.Coroutine](http://docs.unity3d.com/ScriptReference/Coroutine.html) UnloadLevel()

###### public [UnityEngine.Coroutine](http://docs.unity3d.com/ScriptReference/Coroutine.html) QuitApplication()

###### private System.Collections.IEnumerator LoadIntroCoroutine()

###### private System.Collections.IEnumerator LoadLevelCoroutine([ColossalFramework.Packaging.Package.Asset](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package.Asset) asset, string playerScene, string uiScene, [SimulationMetaData](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationMetaData) ngs)

###### private bool DLC(uint id)

###### private System.Collections.IEnumerator SaveLevelCoroutine(string filename)

###### private System.Collections.IEnumerator UnloadLevelCoroutine()

###### private void DestroyAllPrefabs()

###### private System.Collections.IEnumerator QuitApplicationCoroutine()

###### private System.Collections.IEnumerator LoadCustomContent()

###### private System.Collections.IEnumerator EssentialScenesLoaded()

###### private System.Collections.IEnumerator RenderDataReady()

###### private System.Collections.IEnumerator LoadIntroComplete()

###### private void PreLoadLevel()

###### private void PreUnloadLevel()

###### private System.Collections.IEnumerator LoadLevelComplete([SimulationManager.UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### private System.Collections.IEnumerator UnloadLevelComplete()

###### private System.Collections.IEnumerator LoadSimulationData([ColossalFramework.Packaging.Package.Asset](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package.Asset) asset, [SimulationMetaData](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationMetaData) ngs)

###### private System.Collections.IEnumerator SaveSimulationData(string filename)

###### private System.Collections.IEnumerator UnloadSimulationData()

###### public void WaitUntilEssentialScenesLoaded()

###### public void WaitUntilRenderDataReady()

###### public void SetSimulationProgress(float progress)

###### public void QueueLoadingAction(System.Collections.IEnumerator action)

