#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[CornerFurniture](./CornerFurniture.md 'TinyLife.Objects.CornerFurniture')
## CornerFurniture.ShouldConnectTo(TinyLife.Objects.Furniture) Method
This method returns whether this furniture instance should connect to the [neighbor](#TinyLife-Objects-CornerFurniture-ShouldConnectTo(TinyLife-Objects-Furniture)-neighbor 'TinyLife.Objects.CornerFurniture.ShouldConnectTo(TinyLife.Objects.Furniture).neighbor') furniture.  
By default, this is only true if the [FurnitureType](./FurnitureType.md 'TinyLife.Objects.FurnitureType') is the same.  
```csharp
protected virtual bool ShouldConnectTo(TinyLife.Objects.Furniture neighbor);
```
#### Parameters
<a name='TinyLife-Objects-CornerFurniture-ShouldConnectTo(TinyLife-Objects-Furniture)-neighbor'></a>
`neighbor` [Furniture](./Furniture.md 'TinyLife.Objects.Furniture')  
The neighbor furniture  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether they should connect  
