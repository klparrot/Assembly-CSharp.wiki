# class [SimplificationWedge](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationWedge)
**Base Class**: [SimplificationCube](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationCube)  

## Fields
###### public int m_base

###### protected int[] m_axes

###### protected int[] m_signs

###### private float m_uborder

###### private float m_vborder

###### private float m_usize

###### private float m_vsize

###### private float m_uvsize

###### public static Int32[,] vertices

###### public static Int32[,] orientation

###### public static Int32[,] candidateLookup

## Constructors
###### public SimplificationWedge(int thebase, Int32[,] data)

###### static SimplificationWedge()

## Methods
###### public IEnumerable\<int[]\> Cells()

###### public int GetExpansions()

###### public int GetTypeID()

###### public bool Inside(int[] pos)

###### public int ScoreDelta([SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) vol, [ScoreCounter](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.ScoreCounter) counter)

###### public [SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) GetExpansion(int i)

###### public void GetMesh([CellStatus[,,]](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.CellStatus[,,]) data, out List\<[Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)\> volumeVerts, out List\<[Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html)\> volumeNorms, out int[] volumeTriangles, out [Vector2[]](http://docs.unity3d.com/ScriptReference/Vector2.html) volumeUVs)

###### public static bool GetCandidate(int[] root, int number, out [SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) volume)

