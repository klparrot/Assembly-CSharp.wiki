# public class [ThreadingWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadingWrapper)
**Implements**: [IThreading](https://github.com/cities-skylines/ICities/wiki/ICities.IThreading)  

## Fields
###### private [SimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager) m_simulationManager

###### private List\<[IThreadingExtension](https://github.com/cities-skylines/ICities/wiki/ICities.IThreadingExtension)\> m_ThreadingExtensions

## Properties
###### public [IManagers](https://github.com/cities-skylines/ICities/wiki/ICities.IManagers) managers { get; }

###### public DateTime renderTime { get; }

###### public uint renderFrame { get; }

###### public float renderFrameOffset { get; }

###### public DateTime simulationTime { get; }

###### public uint simulationFrame { get; }

###### public uint simulationTick { get; }

###### public bool simulationPaused { get; set; }

###### public int simulationSpeed { get; set; }

###### public TimeSpan timePerFrame { get; }

## Constructors
###### public ThreadingWrapper([SimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager) simulationManager)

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

###### public void QueueMainThread(Action action)

###### public void QueueSimulationThread(Action action)

