# class [Grid3D](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.Grid3D)

## Fields
###### private int[] VOLUME_CANDIDATES

###### public int m_resolution

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_mins

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_size

###### public int[] m_candidateRoot

###### public int[] m_candidateCounter

###### public [CellStatus[,,]](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.CellStatus[,,]) Data

###### public [CellStatus[,,]](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.CellStatus[,,]) m_processed

###### public bool m_onlyCubes

###### public int m_shuffler

###### private const int VOLUME_TYPES = 2

## Constructors
###### public Grid3D(int resolution, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) mins, [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) maxes, bool useWedges)

## Methods
###### public float GetMaxCellSize()

###### public void SetData(int[] loc, [CellStatus](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.CellStatus) value)

###### public void SetData([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, [CellStatus](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.CellStatus) value)

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) CenterPos(int loc0, int loc1, int loc2)

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) GetPos([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) gridCoords)

###### public [Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) OuterPos(Int32[,] volume, int x, int y, int z)

###### public float ToGrid(float pos, int dim)

###### public int[] ToGrid([Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos)

###### private bool CheckCandidate([SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) volume)

###### public void ResetCandidates()

###### public IEnumerable\<[SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume)\> FindNextCandidate()

###### public bool Find([CellStatus](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.CellStatus) value, out int[] loc)

###### public int ScoreFunc(int[] pos)

###### public int ScoreFuncWedge(int[] pos)

###### public int ScoreDelta([SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) vol1, [SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) vol2)

###### public int Score([SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) volume)

###### public int CountInside([SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) volume)

###### public bool Clamp([SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) volume)

###### public int BestExpansion([SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) volume, out [SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) result)

###### public void Mark([CellStatus[,,]](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.CellStatus[,,]) which, [SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) volume, [CellStatus](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.CellStatus) value)

