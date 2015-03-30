# [HarborAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/HarborAI)
**Base Class**: [TransportStationAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/TransportStationAI)  

## Fields
###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_connectionOffset

###### private int m_animalCount

## Methods
###### public void RenderBuildOverlay([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float angle, [ColossalFramework.Math.Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) connectionSegment)

###### public static void RenderHarborPath([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [UnityEngine.Color](http://docs.unity3d.com/ScriptReference/Color.html) color, [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) material, [ColossalFramework.Math.Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) segment)

###### public void ReleaseBuilding(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### public void SimulationStep(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) buildingData, ref [Building.Frame](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building.Frame) frameData)

###### public [ToolBase.ToolErrors](https://github.com/cities-skylines/Assembly-CSharp/wiki/ToolBase.ToolErrors) CheckBuildPosition(ushort relocateID, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, ref float angle, float waterHeight, ref [ColossalFramework.Math.Segment3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Segment3) connectionSegment, out int productionRate, out int constructionCost)

###### public void PlacementFailed()

###### public void PlacementSucceeded()

###### public void CalculateSpawnPosition(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, ref [ColossalFramework.Math.Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) randomizer, [CitizenInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInfo) info, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) target)

###### public void CalculateUnspawnPosition(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data, ref [ColossalFramework.Math.Randomizer](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Randomizer) randomizer, [CitizenInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInfo) info, ushort ignoreInstance, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, out [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) target, out [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) direction, out [CitizenInstance.Flags](https://github.com/cities-skylines/Assembly-CSharp/wiki/CitizenInstance.Flags) specialFlags)

###### private void CreateAnimal(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### private void ReleaseAnimals(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

###### private int CountAnimals(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) data)

