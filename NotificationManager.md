# [NotificationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationManager)
**Base Class**: SimulationManagerBase<[NotificationManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationManager), [NotificationProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationProperties)>  
**Implements**: [IRenderableManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IRenderableManager)  

## Fields
###### public int[] ID_AtlasRegions

###### public int[] ID_Positions

###### public int[] ID_Params

###### public [UnityEngine.Vector4[]](http://docs.unity3d.com/ScriptReference/Vector4.html) m_spriteAtlasRegions

###### public FastList<[NotificationManager.BufferedItem](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationManager.BufferedItem)> m_bufferedItems

###### public [NotificationManager.ItemComparer](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationManager.ItemComparer) m_itemComparer

###### public NotificationManager.GroupData[] m_groupData

###### private NotificationManager.GroupData[] m_groupData2

###### private byte[] m_groupDataCount

###### public [UnityEngine.Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) m_notificationMesh

###### public [UnityEngine.Material](http://docs.unity3d.com/ScriptReference/Material.html) m_notificationMaterial

###### public int m_notificationLayer

###### private bool m_notificationsVisible

###### private float m_notificationAlpha

###### private FastList<[NotificationEvent](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent)> m_events

###### private [CameraController](https://github.com/cities-skylines/Assembly-CSharp/wiki/CameraController) m_cameraController

## Properties
###### public bool NotificationsVisible { get; set; }

## Methods
###### protected void Awake()

###### private void OnDestroy()

###### private void Update()

###### public void InitializeProperties([NotificationProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationProperties) properties)

###### public void DestroyProperties([NotificationProperties](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationProperties) properties)

###### protected void EndRenderingImpl([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### protected void EndOverlayImpl([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### private static void SortItems(NotificationManager.BufferedItem[] buffer, int first, int last)

###### private static int SortItemsPartition(NotificationManager.BufferedItem[] buffer, int first, int last)

###### private void GenerateNotificationMesh()

###### public void AddWaveEvent([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [NotificationEvent.Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) type, [ImmaterialResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resource, float amount, float radius)

###### public void AddWaveEvent([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position1, [NotificationEvent.Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) type1, [ImmaterialResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resource1, float amount1, float radius1, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position2, [NotificationEvent.Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) type2, [ImmaterialResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resource2, float amount2, float radius2)

###### public void AddWaveEvent([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position1, [NotificationEvent.Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) type1, [ImmaterialResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resource1, float amount1, float radius1, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position2, [NotificationEvent.Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) type2, [NaturalResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/NaturalResourceManager.Resource) resource2, float amount2, float radius2)

###### public void AddWaveEvent([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, [NotificationEvent.Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) type, [NaturalResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/NaturalResourceManager.Resource) resource, float amount, float radius)

###### private void AddWaveEvent([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position1, [NotificationEvent.Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) type1, [ImmaterialResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resourceA1, [NaturalResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/NaturalResourceManager.Resource) resourceB1, float amount1, float radius1, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position2, [NotificationEvent.Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) type2, [ImmaterialResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resourceA2, [NaturalResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/NaturalResourceManager.Resource) resourceB2, float amount2, float radius2)

###### private ushort AddWaveEvent(ushort buildingID, ref [Building](https://github.com/cities-skylines/Assembly-CSharp/wiki/Building) buildingData, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position1, [NotificationEvent.Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) type1, [ImmaterialResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resourceA1, [NaturalResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/NaturalResourceManager.Resource) resourceB1, float amount1, float radius1, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position2, [NotificationEvent.Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) type2, [ImmaterialResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/ImmaterialResourceManager.Resource) resourceA2, [NaturalResourceManager.Resource](https://github.com/cities-skylines/Assembly-CSharp/wiki/NaturalResourceManager.Resource) resourceB2, float amount2, float radius2)

###### public void AddEvent([NotificationEvent.Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) type, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float scale)

###### public void AddEvent([NotificationEvent.Type](https://github.com/cities-skylines/Assembly-CSharp/wiki/NotificationEvent.Type) type, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float scale, float delay)

###### public void AddRemovalEvent([Notification.Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) notifications, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float scale)

###### public bool CalculateGroupData(int groupX, int groupZ, int layer, ref int vertexCount, ref int triangleCount, ref int objectCount, ref [RenderGroup.VertexArrays](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.VertexArrays) vertexArrays)

###### public void PopulateGroupData(int groupX, int groupZ, int layer, ref int vertexIndex, ref int triangleIndex, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) groupPosition, [RenderGroup.MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) data, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max, ref float maxRenderDistance, ref float maxInstanceDistance, ref bool requireSurfaceMaps)

###### string IRenderableManager.GetName()

###### [DrawCallData](https://github.com/cities-skylines/Assembly-CSharp/wiki/DrawCallData) IRenderableManager.GetDrawCallData()

###### void IRenderableManager.BeginRendering([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.EndRendering([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.BeginOverlay([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.EndOverlay([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### void IRenderableManager.UndergroundOverlay([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

