# public class [WildlifeSpawnPointAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/WildlifeSpawnPointAI)
**Base Class**: [BuildingAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/BuildingAI)  

## Fields
###### public int m_maxAnimalCount

## Methods
###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) GetColor(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, [InfoMode](https://github.com/cities-skylines/Assembly-CSharp/wiki/InfoManager.InfoMode) infoMode)

###### public void CreateBuilding(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### public void ReleaseBuilding(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### public void BuildingDeactivated(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### public void SimulationStep(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) buildingData, ref [Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building.Frame) frameData)

###### public bool CanUseGroupMesh(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) buildingData)

###### public void CalculateSpawnPosition(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) randomizer, [CitizenInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInfo) info, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) target)

###### public void CalculateUnspawnPosition(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, ref [Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) randomizer, [CitizenInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInfo) info, ushort ignoreInstance, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, out [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) target, out [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) direction, out [Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance.Flags) specialFlags)

###### private void CreateAnimal(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### private void ReleaseAnimals(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### private int CountAnimals(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### public bool IsMarker()

