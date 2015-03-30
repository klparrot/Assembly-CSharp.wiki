# public class [MultiAsyncTaskWrapper](https://github.com/cities-skylines/Assembly-CSharp/wiki/MultiAsyncTaskWrapper)
**Base Class**: [AsyncTaskBase](https://github.com/cities-skylines/Assembly-CSharp/wiki/AsyncTaskBase)  

## Fields
###### private List\<[Task[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task)\> m_Tasks

###### private List\<string\> m_TaskNames

## Properties
###### public string name { get; }

###### public bool completedOrFailed { get; }

###### public bool isExecuting { get; }

## Constructors
###### public MultiAsyncTaskWrapper(List\<string\> taskNames, List\<[Task[]](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task)\> tasks)

## Methods
###### public void SetTask(int index1, int index2, [Task](https://github.com/cities-skylines/ColossalManaged/wiki/ColossalFramework.Threading.Task) task)

###### public void Execute()

