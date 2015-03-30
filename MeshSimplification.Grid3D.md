# [MeshSimplification.Grid3D](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.Grid3D)

## Fields
###### private int[] VOLUME_CANDIDATES

###### public int m_resolution

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_mins

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) m_size

###### public int[] m_candidateRoot

###### public int[] m_candidateCounter

###### public MeshSimplification.CellStatus[,,] Data

###### public MeshSimplification.CellStatus[,,] m_processed

###### public bool m_onlyCubes

###### public int m_shuffler

###### private const int VOLUME_TYPES = 2

## Methods
###### public float GetMaxCellSize()

###### public void SetData(int[] loc, [MeshSimplification.CellStatus](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.CellStatus) value)

###### public void SetData([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos, [MeshSimplification.CellStatus](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.CellStatus) value)

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) CenterPos(int loc0, int loc1, int loc2)

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) GetPos([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) gridCoords)

###### public [UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) OuterPos(System.Int32[,] volume, int x, int y, int z)

###### public float ToGrid(float pos, int dim)

###### public int[] ToGrid([UnityEngine.Vector3](http://docs.unity3d.com/ScriptReference/Vector3.html) pos)

###### private bool CheckCandidate([MeshSimplification.SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) volume)

###### public void ResetCandidates()

###### public System.Collections.Generic.IEnumerable<[MeshSimplification.SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume)> FindNextCandidate()

###### public bool Find([MeshSimplification.CellStatus](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.CellStatus) value, out int[] loc)

###### public int ScoreFunc(int[] pos)

###### public int ScoreFuncWedge(int[] pos)

###### public int ScoreDelta([MeshSimplification.SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) vol1, [MeshSimplification.SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) vol2)

###### public int Score([MeshSimplification.SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) volume)

###### public int CountInside([MeshSimplification.SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) volume)

###### public bool Clamp([MeshSimplification.SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) volume)

###### public int BestExpansion([MeshSimplification.SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) volume, out [MeshSimplification.SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) result)

###### public void Mark(MeshSimplification.CellStatus[,,] which, [MeshSimplification.SimplificationVolume](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.SimplificationVolume) volume, [MeshSimplification.CellStatus](https://github.com/cities-skylines/Assembly-CSharp/wiki/MeshSimplification.CellStatus) value)

