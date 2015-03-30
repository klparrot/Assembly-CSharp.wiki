# [LoadingWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingWrapper)
**Implements**: [ICities.ILoading](https://github.com/cities-skylines/ICities/wiki/ICities.ILoading)  

## Fields
###### private [LoadingManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/LoadingManager) m_loadingManager

###### private System.Collections.Generic.List<[ICities.ILoadingExtension](https://github.com/cities-skylines/ICities/wiki/ICities.ILoadingExtension)> m_LoadingExtensions

## Properties
###### public [ICities.IManagers](https://github.com/cities-skylines/ICities/wiki/ICities.IManagers) managers { get; }

###### public bool loadingComplete { get; }

###### public [ICities.AppMode](https://github.com/cities-skylines/ICities/wiki/ICities.AppMode) currentMode { get; }

###### public string currentTheme { get; set; }

## Methods
###### private void GetImplementations()

###### public void Release()

###### private void OnLoadingExtensionsCreated()

###### private void OnLoadingExtensionsReleased()

###### public void OnLevelLoaded([SimulationManager.UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode)

###### public void OnLevelUnloading()

