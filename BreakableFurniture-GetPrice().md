#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife-Objects 'TinyLife.Objects').[BreakableFurniture](BreakableFurniture 'TinyLife.Objects.BreakableFurniture')
## BreakableFurniture.GetPrice() Method
Returns the price that this object can be bought or sold for.  
Note that, like in the case of the [Painting](Painting 'TinyLife.Objects.Painting'), the returned price isn't necessarily the full price that the object can be sold for. Instead, the price returned here should be the price that this object has when bought or sold from the [FurnitureTool](FurnitureTool 'TinyLife.Tools.FurnitureTool') or similar.  
```csharp
public override float GetPrice();
```
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The object's price  
