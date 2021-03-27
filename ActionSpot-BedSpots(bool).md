#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife-Objects 'TinyLife.Objects').[ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot')
## ActionSpot.BedSpots(bool) Method
A helper method that returns an array of [ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot') instances at the locations that they have to be for a bed.  
The spots returned also contain spots that a person can sit on if there's not already someone laying in the bed.  
This method can be used for single and double beds.  
```csharp
public static TinyLife.Objects.ActionSpot[] BedSpots(bool single=false);
```
#### Parameters
<a name='TinyLife-Objects-ActionSpot-BedSpots(bool)-single'></a>
`single` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the bed in question is a single bed (or a double bed)  
  
#### Returns
[ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
A set of action spots for the bed  
