#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Goals](./TinyLife-Goals.md 'TinyLife.Goals').[JobType](./JobType.md 'TinyLife.Goals.JobType')
## JobType.GetDisplayName(System.Nullable&lt;int&gt;) Method
Returns the display name of this [JobType](./JobType.md 'TinyLife.Goals.JobType'), based on the given [level](#TinyLife-Goals-JobType-GetDisplayName(System-Nullable-int-)-level 'TinyLife.Goals.JobType.GetDisplayName(System.Nullable&lt;int&gt;).level').  
If no level is given, the job's regular name, without the level-based suffix, is returned.  
```csharp
public string GetDisplayName(System.Nullable<int> level=null);
```
#### Parameters
<a name='TinyLife-Goals-JobType-GetDisplayName(System-Nullable-int-)-level'></a>
`level` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The level  
  
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
A localized string representing this job's name  
