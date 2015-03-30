# class [SimplificationCube](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationCube)
**Base Class**: [SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume)  

## Fields
###### public Int32[,] m_data

###### public static Int32[,] dirLookup

## Constructors
###### public SimplificationCube(Int32[,] data)

###### static SimplificationCube()

## Methods
###### public int GetTypeID()

###### public IEnumerable\<int[]\> Cells()

###### public float GetMaxDim()

###### public int ScoreDelta([SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) vol, [ScoreCounter](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.ScoreCounter) counter)

###### public bool Clamp(int min, int max)

###### public int GetExpansions()

###### public [SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) GetExpansion(int i)

###### protected Vector3 GetCorner(int x, int y, int z)

###### protected void AddTriangle(Int32[,] corners, Vector3 normal, List\<Vector3\> verts, List\<Vector3\> norms, List\<int\> triangles)

###### protected void AddQuad(Int32[,] corners, Vector3 normal, List\<Vector3\> verts, List\<Vector3\> norms, List\<int\> triangles)

###### public bool IsWallSolid([CellStatus[,,]](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.CellStatus[,,]) data, int naxis, int ndir)

###### public void AddUVQuad(float umin, float vmin, float umax, float vmax, List\<Vector2\> uvs)

###### public void GetMesh([CellStatus[,,]](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.CellStatus[,,]) data, out List\<Vector3\> volumeVerts, out List\<Vector3\> volumeNorms, out int[] volumeTriangles, out Vector2[] volumeUVs)

###### public static bool GetCandidate(int[] root, int number, out [SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) volume)

