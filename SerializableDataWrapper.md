# public class [SerializableDataWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/SerializableDataWrapper)
**Implements**: [ISerializableData](https://github.com/cities-skylines/ICities/wiki/ICities.ISerializableData)  

## Fields
###### private [SimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager) m_simulationManager

###### private List\<[ISerializableDataExtension](https://github.com/cities-skylines/ICities/wiki/ICities.ISerializableDataExtension)\> m_SerializableDataExtensions

## Properties
###### public [IManagers](https://github.com/cities-skylines/ICities/wiki/ICities.IManagers) managers { get; }

## Constructors
###### public SerializableDataWrapper([SimulationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManager) simulationManager)

## Methods
###### private void GetImplementations()

###### public void Release()

###### private void OnSerializableDataExtensionsCreated()

###### private void OnSerializableDataExtensionsReleased()

###### public void OnLoadData()

###### public void OnSaveData()

###### public string[] EnumerateData()

###### public byte[] LoadData(string id)

###### public void SaveData(string id, byte[] data)

###### public void EraseData(string id)

###### public bool SaveGame(string saveName)

###### public bool LoadGame(string saveName)

