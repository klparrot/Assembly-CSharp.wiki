# public class [VehicleInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo)
**Base Class**: [VehicleInfoBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfoBase)  

## Fields
###### public [ItemClass](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass) m_class

###### public [Placement](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Placement) m_placementStyle

###### public [Availability](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Availability) m_availableIn

###### public [VehicleType](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.VehicleType) m_vehicleType

###### public float m_acceleration

###### public float m_braking

###### public float m_turning

###### public float m_maxSpeed

###### public float m_springs

###### public float m_dampers

###### public float m_nodMultiplier

###### public float m_leanMultiplier

###### public float m_attachOffsetFront

###### public float m_attachOffsetBack

###### public bool m_useColorVariations

###### public [VehicleDoor[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.VehicleDoor) m_doors

###### public [VehicleTrailer[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.VehicleTrailer) m_trailers

###### public [MeshInfo[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.MeshInfo) m_subMeshes

###### public [Effect[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleInfo.Effect) m_effects

###### public [VehicleAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/VehicleAI) m_vehicleAI

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) m_color0

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) m_color1

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) m_color2

###### public [Color](http://docs.unity3d.com/ScriptReference/Color.html) m_color3

###### public bool m_isLargeVehicle

###### public const int VariationCount = 8

## Methods
###### public void InitializePrefab()

###### public void DestroyPrefab()

###### public void RefreshLevelOfDetail()

###### public void CalculateGeneratedInfo()

###### public void CalculateGeneratedInfo([MeshFilter[]](http://docs.unity3d.com/ScriptReference/MeshFilter.html) filters)

###### private void ColorizeElement([Vector3[]](http://docs.unity3d.com/ScriptReference/Vector3.html) vertices, [Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) colors, int[] triangles, int vertex, [Color32](http://docs.unity3d.com/ScriptReference/Color32.html) color, float tolerance, out [Bounds](http://docs.unity3d.com/ScriptReference/Bounds.html) bounds)

###### private void OnDrawGizmosSelected()

###### public [PrefabAI](https://github.com/cities-skylines/Assembly-CSharp/wiki/PrefabAI) GetAI()

###### public void RenderMesh([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public [Service](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Service) GetService()

###### public [SubService](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.SubService) GetSubService()

