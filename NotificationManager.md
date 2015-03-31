# public class [NotificationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationManager)
**Base Class**: [SimulationManagerBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/SimulationManagerBase`2)\<[NotificationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationManager), [NotificationProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationProperties)\>  
**Implements**: [IRenderableManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IRenderableManager)  

## Fields
###### public int[] ID_AtlasRegions

###### public int[] ID_Positions

###### public int[] ID_Params

###### public [Vector4[]](http://docs.unity3d.com/ScriptReference/Vector4.html) m_spriteAtlasRegions

###### public [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[BufferedItem](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationManager.BufferedItem)\> m_bufferedItems

###### public [ItemComparer](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationManager.ItemComparer) m_itemComparer

###### public [GroupData[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationManager.GroupData) m_groupData

###### private [GroupData[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationManager.GroupData) m_groupData2

###### private byte[] m_groupDataCount

###### public [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_notificationMesh

###### public [Material](http://docs.unity3d.com/ScriptReference/Material.html) m_notificationMaterial

###### public int m_notificationLayer

###### private bool m_notificationsVisible

###### private float m_notificationAlpha

###### private [FastList](https://github.com/cities-skylines/Assembly-CSharp/wiki/FastList`1)\<[NotificationEvent](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent)\> m_events

###### private [CameraController](https://github.com/cities-skylines/Assembly-CSharp/wiki/CameraController) m_cameraController

## Properties
###### public bool NotificationsVisible { get; set; }

## Methods
###### protected void Awake()

###### private void OnDestroy()

###### private void Update()

###### public void InitializeProperties([NotificationProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationProperties) properties)

###### public void DestroyProperties([NotificationProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationProperties) properties)

###### protected void EndRenderingImpl([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void EndOverlayImpl([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### private static void SortItems([BufferedItem[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationManager.BufferedItem) buffer, int first, int last)

###### private static int SortItemsPartition([BufferedItem[]](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationManager.BufferedItem) buffer, int first, int last)

###### private void GenerateNotificationMesh()

###### public void AddWaveEvent([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) type, [Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resource, float amount, float radius)

###### public void AddWaveEvent([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position1, [Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) type1, [Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resource1, float amount1, float radius1, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position2, [Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) type2, [Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resource2, float amount2, float radius2)

###### public void AddWaveEvent([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position1, [Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) type1, [Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resource1, float amount1, float radius1, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position2, [Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) type2, [Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/NaturalResourceManager.Resource) resource2, float amount2, float radius2)

###### public void AddWaveEvent([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) type, [Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/NaturalResourceManager.Resource) resource, float amount, float radius)

###### private void AddWaveEvent([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position1, [Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) type1, [Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resourceA1, [Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/NaturalResourceManager.Resource) resourceB1, float amount1, float radius1, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position2, [Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) type2, [Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resourceA2, [Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/NaturalResourceManager.Resource) resourceB2, float amount2, float radius2)

###### private ushort AddWaveEvent(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) buildingData, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position1, [Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) type1, [Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resourceA1, [Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/NaturalResourceManager.Resource) resourceB1, float amount1, float radius1, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position2, [Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) type2, [Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resourceA2, [Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/NaturalResourceManager.Resource) resourceB2, float amount2, float radius2)

###### public void AddEvent([Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) type, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float scale)

###### public void AddEvent([Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) type, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float scale, float delay)

###### public void AddRemovalEvent([Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) notifications, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float scale)

###### public bool CalculateGroupData(int groupX, int groupZ, int layer, ref int vertexCount, ref int triangleCount, ref int objectCount, ref [VertexArrays](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.VertexArrays) vertexArrays)

###### public void PopulateGroupData(int groupX, int groupZ, int layer, ref int vertexIndex, ref int triangleIndex, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) groupPosition, [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) data, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max, ref float maxRenderDistance, ref float maxInstanceDistance, ref bool requireSurfaceMaps)

###### string IRenderableManager.GetName()

###### [DrawCallData](https://github.com/cities-skylines/Assembly-CSharp/wiki/DrawCallData) IRenderableManager.GetDrawCallData()

###### void IRenderableManager.BeginRendering([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.EndRendering([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.BeginOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.EndOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.UndergroundOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

