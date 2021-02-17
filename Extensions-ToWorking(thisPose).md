#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Utilities](./TinyLife-Utilities.md 'TinyLife.Utilities').[Extensions](./Extensions.md 'TinyLife.Utilities.Extensions')
## Extensions.ToWorking(TinyLife.Objects.Person.Pose) Method
Converts the given [Person.Pose](./Person-Pose.md 'TinyLife.Objects.Person.Pose') to a version in which a person is looking as if they were working on something.  
For all standing poses, this returns [WorkingStanding](./Person-Pose.md#Person-Pose-WorkingStanding 'TinyLife.Objects.Person.Pose.WorkingStanding'), and for all sitting poses, [WorkingSitting](./Person-Pose.md#Person-Pose-WorkingSitting 'TinyLife.Objects.Person.Pose.WorkingSitting') is returned.  
```csharp
public static TinyLife.Objects.Person.Pose ToWorking(this TinyLife.Objects.Person.Pose pose);
```
#### Parameters
<a name='TinyLife-Utilities-Extensions-ToWorking(TinyLife-Objects-Person-Pose)-pose'></a>
`pose` [Person.Pose](./Person-Pose.md 'TinyLife.Objects.Person.Pose')  
The pose to convert to a working pose  
  
#### Returns
[Person.Pose](./Person-Pose.md 'TinyLife.Objects.Person.Pose')  
The working version of the given pose  
#### Exceptions
[System.ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException')  
If the given pose does not have a working version  
