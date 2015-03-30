# public class [MeshSimplification](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification)
**Base Class**: Object  

## Methods
###### public static [SimplificationMesh](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationMesh) SimplifyMesh([SimplificationMesh](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationMesh) sourceMesh)

###### public static [SimplificationMesh](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationMesh) SimplifyMesh([SimplificationMesh](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationMesh) sourceMesh, [SimplificationParameters](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationParameters) par)

###### public static void SimplificationPostProcess([SimplificationMesh](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationMesh) generatedMesh, Mesh targetMesh)

###### public static void SimplificationPostProcess([SimplificationMesh](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationMesh) generatedMesh, Mesh targetMesh, [SimplificationParameters](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationParameters) par)

###### private static bool ShootRay(Vector3 from, Vector3 to, List\<[Triangle3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Triangle3)\> tris, out float hitt)

###### public static Vector2 DropComponent(Vector3 v, int i)

###### protected static void VoxelizeModel([Grid3D](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.Grid3D) grid, [SimplificationMesh](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationMesh) mesh)

###### protected static List\<[SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume)\> FitVolumes([Grid3D](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.Grid3D) grid, [SimplificationParameters](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationParameters) par)

###### protected static [SimplificationMesh](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationMesh) BuildMesh(List\<[SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume)\> volumes, [SimplificationMesh](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationMesh) mesh, [Grid3D](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.Grid3D) grid, [SimplificationParameters](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationParameters) par)

###### protected static [SimplificationMesh](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationMesh) SimplifyBuildingInternal([SimplificationMesh](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationMesh) mesh, [SimplificationParameters](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationParameters) par)

###### protected static void CreateUniqueUVs(Mesh mesh, List\<[SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume)\> volumes)

###### public static void DownscaleImage(Color32[] src, Color32[] dst, int srcW, int srcH, int dstW, int dstH)

###### public static void ForceSmoothing(Mesh mesh)

###### public static void ForceSmoothing(Vector3[] srcVertices, Vector3[] srcNormals, Vector4[] srcTangents, Vector3[] dstNormals, Vector4[] dstTangents)

###### public static Vector4[] CalculateTangents(int[] triangles, Vector3[] vertices, Vector2[] uv, Vector3[] normals)

###### public static void CalculateTangents(Mesh mesh)

###### public static Color32 SampleColor(Color32[] colors, int width, int height, Vector2 uv)

###### public static Color32 SampleColor(Color32[] colors, int width, int height, Vector2 uv, Color32 def)

###### public static void BakeTextures(Vector3[] sourceVertices, Vector3[] sourceNormals, Vector4[] sourceTangents, Vector2[] sourceUVS, int[] sourceTriangles, int sourceWidth, int sourceHeight, Color32[] sourceDiffuse, Color32[] sourceXYS, Color32[] sourceACI, Vector3[] targetVertices, Vector3[] targetNormals, Vector4[] targetTangents, Vector2[] targetUVS, int[] targetTriangles, out int targetWidth, out int targetHeight, out Color32[] targetDiffuse, out Color32[] targetXYS, out Color32[] targetACI, bool autoSize, bool emptyOpaque, float sizeBias, float padding, float rayLength, int minSize, int maxSize, int internalSizeBias, int threadCount)

###### private static void BakeThread(Color32[] targetDiffuse, Color32[] targetXYS, Color32[] targetACI, Vector3[] targetVertices, Vector3[] targetNormals, Vector3[] smoothNormals, Vector4[] targetTangents, Vector2[] targetUVS, int[] targetTriangles, int targetWidth, int targetHeight, int targetTriangleStart, int targetTriangleDelta, Color32[] sourceDiffuse, Color32[] sourceXYS, Color32[] sourceACI, Vector3[] sourceVertices, Vector3[] sourceNormals, Vector4[] sourceTangents, Vector2[] sourceUVS, int[] sourceTriangles, int sourceWidth, int sourceHeight, Vector3 sourceMin, Vector3 sourceMax, ushort[] sourceData, object[] locks, float rayLength, ref bool fillEmptyAreas, ref bool completed)

###### public static void CreateCubeProjectedUV(Mesh mesh)

