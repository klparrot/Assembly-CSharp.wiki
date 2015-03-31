# public class [LoadingManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingManager)
**Base Class**: [Singleton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Singleton`1)\<[LoadingManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingManager)\>  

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

###### private Queue\<IEnumerator\> m_mainThreadQueue

###### private Stopwatch m_stopWatch

###### private [LoadingAnimation](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingAnimation) m_loadingAnimation

###### public [LoadingProfilerUI](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingProfilerUI) m_loadingProfilerUI

###### public [LoadingWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingWrapper) m_LoadingWrapper

###### private [IntroLoadedHandler](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingManager.IntroLoadedHandler) m_introLoaded

###### private [LevelLoadedHandler](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingManager.LevelLoadedHandler) m_levelLoaded

###### private [LevelUnloadedHandler](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingManager.LevelUnloadedHandler) m_levelUnloaded

###### private [LevelPreLoadedHandler](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingManager.LevelPreLoadedHandler) m_levelPreLoaded

###### private [LevelPreUnloadedHandler](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingManager.LevelPreUnloadedHandler) m_levelPreUnloaded

## Properties
###### public [LoadingAnimation](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingAnimation) LoadingAnimationComponent { get; }

## Methods
###### private void Awake()

###### private void OnDestroy()

###### private void CreateRelay()

###### private void ReleaseRelay()

###### private void OnApplicationQuit()

###### private void Update()

###### public void SetSceneProgress(float progress)

###### public [Coroutine](http://docs.unity3d.com/ScriptReference/Coroutine.html) LoadIntro()

###### public [Coroutine](http://docs.unity3d.com/ScriptReference/Coroutine.html) LoadLevel([Asset](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package.Asset) asset, string playerScene, string uiScene)

###### public [Coroutine](http://docs.unity3d.com/ScriptReference/Coroutine.html) LoadLevel(string filename, string playerScene, string uiScene)

###### public [Coroutine](http://docs.unity3d.com/ScriptReference/Coroutine.html) LoadLevel(string filename, string playerScene, string uiScene, [SimulationMetaData](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationMetaData) ngs)

###### public [Coroutine](http://docs.unity3d.com/ScriptReference/Coroutine.html) LoadLevel([Asset](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package.Asset) asset, string playerScene, string uiScene, [SimulationMetaData](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationMetaData) ngs)

###### public [Coroutine](http://docs.unity3d.com/ScriptReference/Coroutine.html) SaveLevel(string filename)

###### public [Coroutine](http://docs.unity3d.com/ScriptReference/Coroutine.html) UnloadLevel()

###### public [Coroutine](http://docs.unity3d.com/ScriptReference/Coroutine.html) QuitApplication()

###### private IEnumerator LoadIntroCoroutine()

###### private IEnumerator LoadLevelCoroutine([Asset](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package.Asset) asset, string playerScene, string uiScene, [SimulationMetaData](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationMetaData) ngs)

###### private bool DLC(uint id)

###### private IEnumerator SaveLevelCoroutine(string filename)

###### private IEnumerator UnloadLevelCoroutine()

###### private void DestroyAllPrefabs()

###### private IEnumerator QuitApplicationCoroutine()

###### private IEnumerator LoadCustomContent()

###### private IEnumerator EssentialScenesLoaded()

###### private IEnumerator RenderDataReady()

###### private IEnumerator LoadIntroComplete()

###### private void PreLoadLevel()

###### private void PreUnloadLevel()

###### private IEnumerator LoadLevelComplete([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### private IEnumerator UnloadLevelComplete()

###### private IEnumerator LoadSimulationData([Asset](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Packaging.Package.Asset) asset, [SimulationMetaData](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationMetaData) ngs)

###### private IEnumerator SaveSimulationData(string filename)

###### private IEnumerator UnloadSimulationData()

###### public void WaitUntilEssentialScenesLoaded()

###### public void WaitUntilRenderDataReady()

###### public void SetSimulationProgress(float progress)

###### public void QueueLoadingAction(IEnumerator action)

