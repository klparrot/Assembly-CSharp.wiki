# public class [SimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager)
**Base Class**: [Singleton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Singleton`1)\<[SimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager)\>  

## Fields
###### public [SimulationMetaData](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationMetaData) m_metaData

###### public [ThreadProfiler](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadProfiler) m_simulationProfiler

###### public DateTime m_currentGameTime

###### public [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) m_randomizer

###### public uint m_currentTickIndex

###### public uint m_currentFrameIndex

###### public uint m_currentBuildIndex

###### public uint m_referenceFrameIndex

###### public float m_realTimer

###### public float m_simulationTimer

###### public float m_simulationTimeDelta

###### public float m_simulationTimeSpeed

###### public float m_referenceTimer

###### public [ViewData](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.ViewData) m_simulationView

###### public Dictionary\<string, byte[]\> m_serializableDataStorage

###### public Thread m_simulationThread

###### public TimeSpan m_timePerFrame

###### public long m_timeOffsetTicks

###### public [ManagersWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/ManagersWrapper) m_ManagersWrapper

###### public [SerializableDataWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/SerializableDataWrapper) m_SerializableDataWrapper

###### public [ThreadingWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/ThreadingWrapper) m_ThreadingWrapper

###### private bool m_simulationPaused

###### private bool m_forcedSimulationPause

###### private int m_simulationSpeed

###### private object m_simulationFrameLock

###### private int m_maxFramesBehind

###### private int m_updateCounter

###### private bool m_inSimulationStep

###### private Queue\<[AsyncTaskBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/AsyncTaskBase)\> m_simulationActions

###### private bool m_hasActions

###### private [ViewData](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.ViewData) m_tempView

###### private object m_viewLock

###### private uint[] m_buildIndexHistory

###### public static int SYNCHRONIZE_TIMEOUT

###### private static [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager)\> m_managers

## Properties
###### public bool Terminated { get; }

###### public bool SimulationPaused { get; set; }

###### public bool ForcedSimulationPaused { get; set; }

###### public int SelectedSimulationSpeed { get; set; }

###### public int FinalSimulationSpeed { get; }

## Constructors
###### static SimulationManager()

## Methods
###### private void Awake()

###### private void OnDestroy()

###### private void CreateRelay()

###### private void ReleaseRelay()

###### public static void RegisterManager([Object](http://docs.unity3d.com/ScriptReference/Object.html) manager)

###### public static void RegisterSimulationManager([ISimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager) manager)

###### public static void GetManagers(out [ISimulationManager[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/ISimulationManager) managers, out int count)

###### public void SetView([ViewData](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.ViewData) viewData)

###### private void Update()

###### public DateTime FrameToTime(uint frame)

###### public [AsyncAction](https://github.com/cities-skylines/Assembly-CSharp/wiki/AsyncAction) AddAction(string name, Action action)

###### public [AsyncAction](https://github.com/cities-skylines/Assembly-CSharp/wiki/AsyncAction) AddAction(Action action)

###### public [AsyncTask](https://github.com/cities-skylines/Assembly-CSharp/wiki/AsyncTask) AddAction(string name, IEnumerator action)

###### public [AsyncTask](https://github.com/cities-skylines/Assembly-CSharp/wiki/AsyncTask) AddAction(IEnumerator action)

###### public AsyncTask\<T\> AddAction(string name, IEnumerator\<T\> action)

###### public AsyncTask\<T\> AddAction(IEnumerator\<T\> action)

###### private void FixedUpdate()

###### public bool IsRecentBuildIndex(uint buildIndex)

###### private void SimulationThread()

###### private void SimulationStep()

###### public static void Managers_UpdateData([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode, float minProgress, float maxProgress)

###### public static void Managers_LateUpdateData([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode, float minProgress, float maxProgress)

###### private void LateUpdateData([UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode, float minProgress, float maxProgress)

