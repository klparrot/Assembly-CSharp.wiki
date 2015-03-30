# public struct [Notification](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification)
**Base Class**: ValueType  

## Fields
###### public const int ProblemCount = 29

## Methods
###### public static void RenderInstance([CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) problems, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float scale)

###### public static bool CalculateGroupData(ref int vertexCount, ref int triangleCount, ref int objectCount, ref [VertexArrays](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.VertexArrays) vertexArrays)

###### public static void PopulateGroupData([Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) problems, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float scale, int groupX, int groupZ, ref int vertexIndex, ref int triangleIndex, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) groupPosition, [MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) data, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, ref [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max, ref float maxRenderDistance, ref float maxInstanceDistance)

###### public static [Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) AddProblems([Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) problems1, [Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) problems2)

###### public static [Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) RemoveProblems([Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) problems1, [Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) problems2)

