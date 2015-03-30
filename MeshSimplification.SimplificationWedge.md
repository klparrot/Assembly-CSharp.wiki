# [MeshSimplification.SimplificationWedge](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationWedge)
**Base Class**: [MeshSimplification.SimplificationCube](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationCube)  

## Fields
###### public int m_base

###### protected int[] m_axes

###### protected int[] m_signs

###### private float m_uborder

###### private float m_vborder

###### private float m_usize

###### private float m_vsize

###### private float m_uvsize

###### public static System.Int32[,] vertices

###### public static System.Int32[,] orientation

###### public static System.Int32[,] candidateLookup

## Methods
###### public System.Collections.Generic.IEnumerable<int[]> Cells()

###### public int GetExpansions()

###### public int GetTypeID()

###### public bool Inside(int[] pos)

###### public int ScoreDelta([MeshSimplification.SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) vol, [MeshSimplification.ScoreCounter](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.ScoreCounter) counter)

###### public [MeshSimplification.SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) GetExpansion(int i)

###### public void GetMesh(MeshSimplification.CellStatus[,,] data, out System.Collections.Generic.List<[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)> volumeVerts, out System.Collections.Generic.List<[UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)> volumeNorms, out int[] volumeTriangles, out [UnityEngine.Vector2[]](http://docs.unity3d.com/ScriptReference/Vector2.html) volumeUVs)

###### public static bool GetCandidate(int[] root, int number, out [MeshSimplification.SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) volume)

