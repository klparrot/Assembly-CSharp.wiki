# [LivestockExtractorAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/LivestockExtractorAI)
**Base Class**: [IndustrialExtractorAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/IndustrialExtractorAI)  

## Methods
###### public void CreateBuilding(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### public void ReleaseBuilding(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### public void BuildingDeactivated(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### protected void SimulationStepActive(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) buildingData, ref [Building.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building.Frame) frameData)

###### public void CalculateSpawnPosition(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, ref [ColossalFramework.Math.Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) randomizer, [CitizenInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInfo) info, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) target)

###### public void CalculateUnspawnPosition(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, ref [ColossalFramework.Math.Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) randomizer, [CitizenInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInfo) info, ushort ignoreInstance, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) target, out [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) direction, out [CitizenInstance.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance.Flags) specialFlags)

###### private void CreateAnimal(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### private void ReleaseAnimals(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### private int CountAnimals(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### private int TargetAnimals(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

