#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[AbstractSpot](./AbstractSpot.md 'TinyLife.Objects.AbstractSpot')
## AbstractSpot.Group Field
The groups that this spot has, which is interpreted as a bit flag.  
Two action spots with overlapping groups ((g1 AND g2) != 0) cannot both be occupied by two different people.  
This is used by things lke [TinyLife.Objects.FurnitureType.ModernBed](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.ModernBed 'TinyLife.Objects.FurnitureType.ModernBed') to stop people from sitting on a side there someone is already sleeping.  
By default, this is set to 0, meaning there is no group set.  
```csharp
public int Group;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
