# [MultiAsyncTaskWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/MultiAsyncTaskWrapper)
**Base Class**: [AsyncTaskBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/AsyncTaskBase)  

## Fields
###### private System.Collections.Generic.List<ColossalFramework.Threading.Task[]> m_Tasks

###### private System.Collections.Generic.List<string> m_TaskNames

## Properties
###### public string name { get; }

###### public bool completedOrFailed { get; }

###### public bool isExecuting { get; }

## Methods
###### public void SetTask(int index1, int index2, [ColossalFramework.Threading.Task](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task) task)

###### public void Execute()

