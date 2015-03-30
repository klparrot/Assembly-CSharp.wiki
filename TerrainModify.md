# [TerrainModify](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify)

## Methods
###### public static void UpdateArea(float minX, float minZ, float maxX, float maxZ, bool heights, bool surface, bool zones)

###### public static void UpdateArea(int minX, int minZ, int maxX, int maxZ, bool heights, bool surface, bool zones)

###### public static void BeginUpdateArea()

###### public static void EndUpdateArea()

###### private static void UpdateAreaImplementation()

###### public static void ApplyQuad([UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) a, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) b, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) c, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) d, [ItemClass.Zone](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Zone) zone, bool occupied, float angle, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) pos, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) xDir, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) zDir, int xs, int xe, int zs, int ze)

###### private static float GetAdjustedLength([UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) a, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) b)

###### public static void ApplyQuad([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) a, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) b, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) c, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) d, [TerrainModify.Edges](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify.Edges) edges, [TerrainModify.Heights](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify.Heights) heights, [TerrainModify.Surface](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify.Surface) surface)

###### private static float SqrOffset([UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) a, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) b, [UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) p)

###### private static float SqrOffset([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) ab, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pa)

###### private static float SolveDown([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) a, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) b, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) r)

###### public static void SolveDown([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) a, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) b, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) r, out float u, out float v, out float t)

###### public static void ApplyQuad([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) a, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) b, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) c, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) d, [TerrainModify.Edges](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify.Edges) edges, [TerrainModify.Heights](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify.Heights) heights, float[] heightArray)

###### private static void ApplyQuad([ColossalFramework.Math.Quad2](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Quad2) quad, [TerrainModify.Edges](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify.Edges) edges, [TerrainModify.Surface](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify.Surface) surface)

