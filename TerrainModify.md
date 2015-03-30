# public static class [TerrainModify](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify)

## Methods
###### public static void UpdateArea(float minX, float minZ, float maxX, float maxZ, bool heights, bool surface, bool zones)

###### public static void UpdateArea(int minX, int minZ, int maxX, int maxZ, bool heights, bool surface, bool zones)

###### public static void BeginUpdateArea()

###### public static void EndUpdateArea()

###### private static void UpdateAreaImplementation()

###### public static void ApplyQuad(Vector2 a, Vector2 b, Vector2 c, Vector2 d, [Zone](https://github.com/cities-skylines/Assembly-CSharp/wiki/ItemClass.Zone) zone, bool occupied, float angle, Vector2 pos, Vector2 xDir, Vector2 zDir, int xs, int xe, int zs, int ze)

###### private static float GetAdjustedLength(Vector2 a, Vector2 b)

###### public static void ApplyQuad(Vector3 a, Vector3 b, Vector3 c, Vector3 d, [Edges](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify.Edges) edges, [Heights](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify.Heights) heights, [Surface](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify.Surface) surface)

###### private static float SqrOffset(Vector2 a, Vector2 b, Vector2 p)

###### private static float SqrOffset(Vector3 ab, Vector3 pa)

###### private static float SolveDown(Vector3 a, Vector3 b, Vector3 r)

###### public static void SolveDown(Vector3 a, Vector3 b, Vector3 r, out float u, out float v, out float t)

###### public static void ApplyQuad(Vector3 a, Vector3 b, Vector3 c, Vector3 d, [Edges](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify.Edges) edges, [Heights](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify.Heights) heights, float[] heightArray)

###### private static void ApplyQuad([Quad2](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Quad2) quad, [Edges](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify.Edges) edges, [Surface](https://github.com/cities-skylines/Assembly-CSharp/wiki/TerrainModify.Surface) surface)

