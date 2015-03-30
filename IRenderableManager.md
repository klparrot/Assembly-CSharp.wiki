# public interface [IRenderableManager](https://github.com/cities-skylines/Assembly-CSharp/wiki/IRenderableManager)

## Methods
###### public string GetName()

###### public [DrawCallData](https://github.com/cities-skylines/Assembly-CSharp/wiki/DrawCallData) GetDrawCallData()

###### public void BeginRendering([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void EndRendering([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void BeginOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void EndOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void UndergroundOverlay([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo)

###### public void InitRenderData()

###### public bool CalculateGroupData(int groupX, int groupZ, int layer, ref int vertexCount, ref int triangleCount, ref int objectCount, ref [VertexArrays](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.VertexArrays) vertexArrays)

###### public void PopulateGroupData(int groupX, int groupZ, int layer, ref int vertexIndex, ref int triangleIndex, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) groupPosition, [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) data, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max, ref float maxRenderDistance, ref float maxInstanceDistance, ref bool requireSurfaceMaps)

