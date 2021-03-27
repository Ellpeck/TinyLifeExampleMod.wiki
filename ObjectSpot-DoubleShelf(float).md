#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife-Objects 'TinyLife.Objects').[ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot')
## ObjectSpot.DoubleShelf(float) Method
A helper method to create a set of [ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot') instances for things that can store two objects side by side (or one big object in the center).  
This method is used by furniture like the [TinyLife.Objects.FurnitureType.SimpleDrawer](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.SimpleDrawer 'TinyLife.Objects.FurnitureType.SimpleDrawer').  
```csharp
public static TinyLife.Objects.ObjectSpot[] DoubleShelf(float height=1f);
```
#### Parameters
<a name='TinyLife-Objects-ObjectSpot-DoubleShelf(float)-height'></a>
`height` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The height of the object's spots. Defaults to 1.  
  
#### Returns
[ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
A set of object spots for shelf-like objects  
