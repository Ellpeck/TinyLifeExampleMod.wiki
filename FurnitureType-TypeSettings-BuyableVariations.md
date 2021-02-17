#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[FurnitureType](./FurnitureType.md 'TinyLife.Objects.FurnitureType').[FurnitureType.TypeSettings](./FurnitureType-TypeSettings.md 'TinyLife.Objects.FurnitureType.TypeSettings')
## FurnitureType.TypeSettings.BuyableVariations Field
An array of actions that can modify the passed [Furniture](./Furniture.md 'TinyLife.Objects.Furniture') instance.  
If this is set, additional variations of this furniture type will show up in the [FurnitureTool](./FurnitureTool.md 'TinyLife.Tools.FurnitureTool'), and buying them will invoke this action that can then modify the furniture type.  
This is used, for example, for [TinyLife.Objects.FurnitureType.FoodPlate](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.FoodPlate 'TinyLife.Objects.FurnitureType.FoodPlate') and [TinyLife.Objects.FurnitureType.CustomPainting](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.CustomPainting 'TinyLife.Objects.FurnitureType.CustomPainting').  
```csharp
public Action<Furniture>[] BuyableVariations;
```
#### Field Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[Furniture](./Furniture.md 'TinyLife.Objects.Furniture')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
