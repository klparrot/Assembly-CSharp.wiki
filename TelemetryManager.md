# public class [TelemetryManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/TelemetryManager)
**Base Class**: [Singleton](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Singleton`1)\<[TelemetryManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/TelemetryManager)\>  

## Methods
###### private void Awake()

###### public void OnExceptionForwarded(Exception ex)

###### public void SessionLoaded(long mainTime, long scenesTime, long simulationTime)

###### public void StartSession(string mapName, string playerMap, [UpdateMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager.UpdateMode) mode, [SimulationMetaData](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationMetaData) ngs)

###### public void EndSession([Availability](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Availability) availability)

###### public void CustomContentInfo(int buildingsCount, int propsCount, int treeCount)

###### public void ParadoxLogin(bool autoLogin)

###### public void ParadoxAccountCreated()

###### private void OnApplicationQuit()

###### public void MilestoneUnlocked([MilestoneInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/MilestoneInfo) info)

###### public void OnStoreClicked()

###### public void OnFeedClicked(uint steamAppID)

###### public void OnFeedClicked(string url)

