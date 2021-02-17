#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[ObjectSpot](./ObjectSpot.md 'TinyLife.Objects.ObjectSpot')
## ObjectSpot.CounterSpots(bool) Method
A helper method to create a set of [ObjectSpot](./ObjectSpot.md 'TinyLife.Objects.ObjectSpot') instnaces for counters and stoves.  
The resulting set contains a single object spot for [SmallObject](./ObjectCategory.md#ObjectCategory-SmallObject 'TinyLife.Objects.ObjectCategory.SmallObject') and [CounterObject](./ObjectCategory.md#ObjectCategory-CounterObject 'TinyLife.Objects.ObjectCategory.CounterObject') object, or [TinyLife.Objects.FurnitureType.PreparedFood](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.PreparedFood 'TinyLife.Objects.FurnitureType.PreparedFood') and [TinyLife.Objects.FurnitureType.Pot](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.Pot 'TinyLife.Objects.FurnitureType.Pot') if [stove](#TinyLife-Objects-ObjectSpot-CounterSpots(bool)-stove 'TinyLife.Objects.ObjectSpot.CounterSpots(bool).stove') is true.  
```csharp
public static TinyLife.Objects.ObjectSpot[] CounterSpots(bool stove=false);
```
#### Parameters
<a name='TinyLife-Objects-ObjectSpot-CounterSpots(bool)-stove'></a>
`stove` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the object is a stove (or a counter)  
  
#### Returns
[ObjectSpot](./ObjectSpot.md 'TinyLife.Objects.ObjectSpot')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
A set of object spots for the stove or counter  
