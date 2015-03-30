# public static class [TerrainModify](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify)

## Methods
###### public static void UpdateArea(float minX, float minZ, float maxX, float maxZ, bool heights, bool surface, bool zones)

###### public static void UpdateArea(int minX, int minZ, int maxX, int maxZ, bool heights, bool surface, bool zones)

###### public static void BeginUpdateArea()

###### public static void EndUpdateArea()

###### private static void UpdateAreaImplementation()

###### public static void ApplyQuad([Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) a, [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) b, [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) c, [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) d, [Zone](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Zone) zone, bool occupied, float angle, [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) pos, [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) xDir, [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) zDir, int xs, int xe, int zs, int ze)

###### private static float GetAdjustedLength([Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) a, [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) b)

###### public static void ApplyQuad([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) a, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) b, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) c, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) d, [Edges](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify.Edges) edges, [Heights](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify.Heights) heights, [Surface](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify.Surface) surface)

###### private static float SqrOffset([Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) a, [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) b, [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) p)

###### private static float SqrOffset([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) ab, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pa)

###### private static float SolveDown([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) a, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) b, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) r)

###### public static void SolveDown([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) a, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) b, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) r, out float u, out float v, out float t)

###### public static void ApplyQuad([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) a, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) b, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) c, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) d, [Edges](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify.Edges) edges, [Heights](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify.Heights) heights, float[] heightArray)

###### private static void ApplyQuad([Quad2](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Quad2) quad, [Edges](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify.Edges) edges, [Surface](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify.Surface) surface)

