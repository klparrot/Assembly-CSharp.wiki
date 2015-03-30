# [ThreadingWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadingWrapper)
**Implements**: [ICities.IThreading](https://github.com/cities-skylines/ICities/wiki/ICities.IThreading)  

## Fields
###### private [SimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager) m_simulationManager

###### private System.Collections.Generic.List<[ICities.IThreadingExtension](https://github.com/cities-skylines/ICities/wiki/ICities.IThreadingExtension)> m_ThreadingExtensions

## Properties
###### public [ICities.IManagers](https://github.com/cities-skylines/ICities/wiki/ICities.IManagers) managers { get; }

###### public System.DateTime renderTime { get; }

###### public uint renderFrame { get; }

###### public float renderFrameOffset { get; }

###### public System.DateTime simulationTime { get; }

###### public uint simulationFrame { get; }

###### public uint simulationTick { get; }

###### public bool simulationPaused { get; set; }

###### public int simulationSpeed { get; set; }

###### public System.TimeSpan timePerFrame { get; }

## Methods
###### private void GetImplementations()

###### public void Release()

###### private void OnThreadingExtensionsCreated()

###### private void OnThreadingExtensionsReleased()

###### public void OnUpdate(float realTimeDelta, float simulationTimeDelta)

###### public void OnBeforeSimulationTick()

###### public void OnBeforeSimulationFrame()

###### public void OnAfterSimulationFrame()

###### public void OnAfterSimulationTick()

###### public void QueueMainThread(System.Action action)

###### public void QueueSimulationThread(System.Action action)

