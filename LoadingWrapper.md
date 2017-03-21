# public class [LoadingWrapper](https://github.com/klparrot/Assembly-CSharp/wiki/LoadingWrapper)
**Implements**: [ILoading](https://github.com/klparrot/ICities/wiki/ICities.ILoading)  

## Fields
###### private [LoadingManager](https://github.com/klparrot/Assembly-CSharp/wiki/LoadingManager) m_loadingManager

###### private List\<[ILoadingExtension](https://github.com/klparrot/ICities/wiki/ICities.ILoadingExtension)\> m_LoadingExtensions

## Properties
###### public [IManagers](https://github.com/klparrot/ICities/wiki/ICities.IManagers) managers { get; }

###### public bool loadingComplete { get; }

###### public [AppMode](https://github.com/klparrot/ICities/wiki/ICities.AppMode) currentMode { get; }

###### public string currentTheme { get; set; }

## Constructors
###### public LoadingWrapper([LoadingManager](https://github.com/klparrot/Assembly-CSharp/wiki/LoadingManager) loadingManager)

## Methods
###### private void GetImplementations()

###### public void Release()

###### private void OnLoadingExtensionsCreated()

###### private void OnLoadingExtensionsReleased()

###### public void OnLevelLoaded([UpdateMode](https://github.com/klparrot/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### public void OnLevelUnloading()

