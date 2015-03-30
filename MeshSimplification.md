# public class [MeshSimplification](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification)
**Base Class**: [Object](http://docs.unity3d.com/ScriptReference/Object.html)  

## Methods
###### public static [SimplificationMesh](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationMesh) SimplifyMesh([SimplificationMesh](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationMesh) sourceMesh)

###### public static [SimplificationMesh](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationMesh) SimplifyMesh([SimplificationMesh](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationMesh) sourceMesh, [SimplificationParameters](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationParameters) par)

###### public static void SimplificationPostProcess([SimplificationMesh](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationMesh) generatedMesh, [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) targetMesh)

###### public static void SimplificationPostProcess([SimplificationMesh](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationMesh) generatedMesh, [Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) targetMesh, [SimplificationParameters](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationParameters) par)

###### private static bool ShootRay([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) from, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) to, List\<[Triangle3](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Math.Triangle3)\> tris, out float hitt)

###### public static [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) DropComponent([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) v, int i)

###### protected static void VoxelizeModel([Grid3D](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.Grid3D) grid, [SimplificationMesh](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationMesh) mesh)

###### protected static List\<[SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume)\> FitVolumes([Grid3D](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.Grid3D) grid, [SimplificationParameters](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationParameters) par)

###### protected static [SimplificationMesh](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationMesh) BuildMesh(List\<[SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume)\> volumes, [SimplificationMesh](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationMesh) mesh, [Grid3D](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.Grid3D) grid, [SimplificationParameters](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationParameters) par)

###### protected static [SimplificationMesh](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationMesh) SimplifyBuildingInternal([SimplificationMesh](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationMesh) mesh, [SimplificationParameters](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationParameters) par)

###### protected static void CreateUniqueUVs([Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) mesh, List\<[SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume)\> volumes)

###### public static void DownscaleImage([Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) src, [Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) dst, int srcW, int srcH, int dstW, int dstH)

###### public static void ForceSmoothing([Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) mesh)

###### public static void ForceSmoothing([Vector3[]](http://docs.unity3d.com/ScriptReference/Vector3.html) srcVertices, [Vector3[]](http://docs.unity3d.com/ScriptReference/Vector3.html) srcNormals, [Vector4[]](http://docs.unity3d.com/ScriptReference/Vector4.html) srcTangents, [Vector3[]](http://docs.unity3d.com/ScriptReference/Vector3.html) dstNormals, [Vector4[]](http://docs.unity3d.com/ScriptReference/Vector4.html) dstTangents)

###### public static [Vector4[]](http://docs.unity3d.com/ScriptReference/Vector4.html) CalculateTangents(int[] triangles, [Vector3[]](http://docs.unity3d.com/ScriptReference/Vector3.html) vertices, [Vector2[]](http://docs.unity3d.com/ScriptReference/Vector2.html) uv, [Vector3[]](http://docs.unity3d.com/ScriptReference/Vector3.html) normals)

###### public static void CalculateTangents([Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) mesh)

###### public static [Color32](http://docs.unity3d.com/ScriptReference/Color32.html) SampleColor([Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) colors, int width, int height, [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) uv)

###### public static [Color32](http://docs.unity3d.com/ScriptReference/Color32.html) SampleColor([Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) colors, int width, int height, [Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html) uv, [Color32](http://docs.unity3d.com/ScriptReference/Color32.html) def)

###### public static void BakeTextures([Vector3[]](http://docs.unity3d.com/ScriptReference/Vector3.html) sourceVertices, [Vector3[]](http://docs.unity3d.com/ScriptReference/Vector3.html) sourceNormals, [Vector4[]](http://docs.unity3d.com/ScriptReference/Vector4.html) sourceTangents, [Vector2[]](http://docs.unity3d.com/ScriptReference/Vector2.html) sourceUVS, int[] sourceTriangles, int sourceWidth, int sourceHeight, [Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) sourceDiffuse, [Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) sourceXYS, [Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) sourceACI, [Vector3[]](http://docs.unity3d.com/ScriptReference/Vector3.html) targetVertices, [Vector3[]](http://docs.unity3d.com/ScriptReference/Vector3.html) targetNormals, [Vector4[]](http://docs.unity3d.com/ScriptReference/Vector4.html) targetTangents, [Vector2[]](http://docs.unity3d.com/ScriptReference/Vector2.html) targetUVS, int[] targetTriangles, out int targetWidth, out int targetHeight, out [Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) targetDiffuse, out [Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) targetXYS, out [Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) targetACI, bool autoSize, bool emptyOpaque, float sizeBias, float padding, float rayLength, int minSize, int maxSize, int internalSizeBias, int threadCount)

###### private static void BakeThread([Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) targetDiffuse, [Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) targetXYS, [Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) targetACI, [Vector3[]](http://docs.unity3d.com/ScriptReference/Vector3.html) targetVertices, [Vector3[]](http://docs.unity3d.com/ScriptReference/Vector3.html) targetNormals, [Vector3[]](http://docs.unity3d.com/ScriptReference/Vector3.html) smoothNormals, [Vector4[]](http://docs.unity3d.com/ScriptReference/Vector4.html) targetTangents, [Vector2[]](http://docs.unity3d.com/ScriptReference/Vector2.html) targetUVS, int[] targetTriangles, int targetWidth, int targetHeight, int targetTriangleStart, int targetTriangleDelta, [Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) sourceDiffuse, [Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) sourceXYS, [Color32[]](http://docs.unity3d.com/ScriptReference/Color32.html) sourceACI, [Vector3[]](http://docs.unity3d.com/ScriptReference/Vector3.html) sourceVertices, [Vector3[]](http://docs.unity3d.com/ScriptReference/Vector3.html) sourceNormals, [Vector4[]](http://docs.unity3d.com/ScriptReference/Vector4.html) sourceTangents, [Vector2[]](http://docs.unity3d.com/ScriptReference/Vector2.html) sourceUVS, int[] sourceTriangles, int sourceWidth, int sourceHeight, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) sourceMin, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) sourceMax, ushort[] sourceData, object[] locks, float rayLength, ref bool fillEmptyAreas, ref bool completed)

###### public static void CreateCubeProjectedUV([Mesh](http://docs.unity3d.com/ScriptReference/Mesh.html) mesh)

