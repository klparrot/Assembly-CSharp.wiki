# [PrefabCollection<T>](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabCollection`1)

## Fields
###### private static [ColossalFramework.IO.EncodedArray.UShort](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.EncodedArray.UShort) m_encodedArray

###### private static object m_prefabLock

###### private static bool m_bindingsDirty

###### private static FastList<PrefabCollection<T>> m_simulationPrefabs

###### private static FastList<PrefabCollection<T>> m_scenePrefabs

###### private static System.Collections.Generic.Dictionary<string, PrefabCollection<T>> m_prefabDict

## Methods
###### public static int LoadedCount()

###### public static T GetLoaded(uint index)

###### public static T FindLoaded(string name)

###### public static void InitializePrefabs(string collection, T[] prefabs, string[] replaces)

###### public static void InitializePrefabs(string collection, T prefab, string replace)

###### private static void InitializePrefabImpl(string collection, T prefab, string replace)

###### public static void DestroyPrefabs(string collection, T[] prefabs, string[] replaces)

###### public static void DestroyAll()

###### public static int PrefabCount()

###### public static T GetPrefab(uint index)

###### public static string PrefabName(uint index)

###### public static void BeginSerialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public static void Serialize(uint index)

###### public static void EndSerialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public static void BeginDeserialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public static uint Deserialize()

###### public static void EndDeserialize([ColossalFramework.IO.DataSerializer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.IO.DataSerializer) s)

###### public static void BindPrefabs()

