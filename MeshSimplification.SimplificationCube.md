# [MeshSimplification.SimplificationCube](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationCube)
**Base Class**: [MeshSimplification.SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume)  

## Fields
###### public System.Int32[,] m_data

###### public static System.Int32[,] dirLookup

## Methods
###### public int GetTypeID()

###### public System.Collections.Generic.IEnumerable<int[]> Cells()

###### public float GetMaxDim()

###### public int ScoreDelta([MeshSimplification.SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) vol, [MeshSimplification.ScoreCounter](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.ScoreCounter) counter)

###### public bool Clamp(int min, int max)

###### public int GetExpansions()

###### public [MeshSimplification.SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) GetExpansion(int i)

###### protected [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) GetCorner(int x, int y, int z)

###### protected void AddTriangle(System.Int32[,] corners, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) normal, System.Collections.Generic.List<[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)> verts, System.Collections.Generic.List<[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)> norms, System.Collections.Generic.List<int> triangles)

###### protected void AddQuad(System.Int32[,] corners, [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) normal, System.Collections.Generic.List<[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)> verts, System.Collections.Generic.List<[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)> norms, System.Collections.Generic.List<int> triangles)

###### public bool IsWallSolid(MeshSimplification.CellStatus[,,] data, int naxis, int ndir)

###### public void AddUVQuad(float umin, float vmin, float umax, float vmax, System.Collections.Generic.List<[UnityEngine.Vector2](http://docs.unity3d.com/ScriptReference/Vector2.html)> uvs)

###### public void GetMesh(MeshSimplification.CellStatus[,,] data, out System.Collections.Generic.List<[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)> volumeVerts, out System.Collections.Generic.List<[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)> volumeNorms, out int[] volumeTriangles, out [UnityEngine.Vector2[]](http://docs.unity3d.com/ScriptReference/Vector2.html) volumeUVs)

###### public static bool GetCandidate(int[] root, int number, out [MeshSimplification.SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) volume)

