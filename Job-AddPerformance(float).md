#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Goals](./TinyLife-Goals.md 'TinyLife.Goals').[Job](./Job.md 'TinyLife.Goals.Job')
## Job.AddPerformance(float) Method
Adds (or removes) the given amount of performance to this job's [Performance](./Job-Performance.md 'TinyLife.Goals.Job.Performance').  
If the total [Performance](./Job-Performance.md 'TinyLife.Goals.Job.Performance') rolls over (below 0 or above 1), [AddLevel(int)](./Job-AddLevel(int).md 'TinyLife.Goals.Job.AddLevel(int)') is called and the performace is reset accordingly.  
```csharp
public void AddPerformance(float performance);
```
#### Parameters
<a name='TinyLife-Goals-Job-AddPerformance(float)-performance'></a>
`performance` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The amount to add or remove to the current performance  
  
