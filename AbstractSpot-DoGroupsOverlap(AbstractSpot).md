#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[AbstractSpot](./AbstractSpot.md 'TinyLife.Objects.AbstractSpot')
## AbstractSpot.DoGroupsOverlap(TinyLife.Objects.AbstractSpot) Method
Returns whether the passed [AbstractSpot](./AbstractSpot.md 'TinyLife.Objects.AbstractSpot')'s [Group](./AbstractSpot-Group.md 'TinyLife.Objects.AbstractSpot.Group') and this spot's Group overlap.  
Two overlapping groups are groups for which (g1 AND g2) != 0.  
```csharp
public bool DoGroupsOverlap(TinyLife.Objects.AbstractSpot other);
```
#### Parameters
<a name='TinyLife-Objects-AbstractSpot-DoGroupsOverlap(TinyLife-Objects-AbstractSpot)-other'></a>
`other` [AbstractSpot](./AbstractSpot.md 'TinyLife.Objects.AbstractSpot')  
The action spot whose groups to compare  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether at least one group overlaps  
