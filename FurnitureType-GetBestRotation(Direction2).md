#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[FurnitureType](./FurnitureType.md 'TinyLife.Objects.FurnitureType')
## FurnitureType.GetBestRotation(MLEM.Misc.Direction2) Method
Returns a [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2') that is closest to [goal](#TinyLife-Objects-FurnitureType-GetBestRotation(MLEM-Misc-Direction2)-goal 'TinyLife.Objects.FurnitureType.GetBestRotation(MLEM.Misc.Direction2).goal'), but that this object is allowed to have.  
The return value is guaranteed to be contained in [Rotations](./FurnitureType-Rotations.md 'TinyLife.Objects.FurnitureType.Rotations') and have the same verticality as [goal](#TinyLife-Objects-FurnitureType-GetBestRotation(MLEM-Misc-Direction2)-goal 'TinyLife.Objects.FurnitureType.GetBestRotation(MLEM.Misc.Direction2).goal'), or be the same value.  
```csharp
public MLEM.Misc.Direction2 GetBestRotation(MLEM.Misc.Direction2 goal);
```
#### Parameters
<a name='TinyLife-Objects-FurnitureType-GetBestRotation(MLEM-Misc-Direction2)-goal'></a>
`goal` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The goal rotation  
  
#### Returns
[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The closest possible rotation to the goal rotation  
