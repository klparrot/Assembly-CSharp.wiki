# [Notification](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification)
**Base Class**: System.ValueType  

## Fields
###### public const int ProblemCount = 29

## Methods
###### public static void RenderInstance([RenderManager.CameraInfo](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderManager.CameraInfo) cameraInfo, [Notification.Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) problems, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float scale)

###### public static bool CalculateGroupData(ref int vertexCount, ref int triangleCount, ref int objectCount, ref [RenderGroup.VertexArrays](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.VertexArrays) vertexArrays)

###### public static void PopulateGroupData([Notification.Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) problems, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) position, float scale, int groupX, int groupZ, ref int vertexIndex, ref int triangleIndex, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) groupPosition, [RenderGroup.MeshData](https://github.com/cities-skylines/Assembly-CSharp/wiki/RenderGroup.MeshData) data, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) min, ref [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) max, ref float maxRenderDistance, ref float maxInstanceDistance)

###### public static [Notification.Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) AddProblems([Notification.Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) problems1, [Notification.Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) problems2)

###### public static [Notification.Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) RemoveProblems([Notification.Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) problems1, [Notification.Problem](https://github.com/cities-skylines/Assembly-CSharp/wiki/Notification.Problem) problems2)

