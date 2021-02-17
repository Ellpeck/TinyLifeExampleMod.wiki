#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Tools](./TinyLife-Tools.md 'TinyLife.Tools').[FurniturePlacer](./FurniturePlacer.md 'TinyLife.Tools.FurniturePlacer')
## FurniturePlacer.SelectFurniture(TinyLife.Objects.FurnitureType, TinyLife.Objects.Furniture, System.Action&lt;TinyLife.Objects.Furniture&gt;, MLEM.Misc.Direction2, int[], bool) Method
Selects the given [FurnitureType](./FurnitureType.md 'TinyLife.Objects.FurnitureType').  
If [exact](#TinyLife-Tools-FurniturePlacer-SelectFurniture(TinyLife-Objects-FurnitureType_TinyLife-Objects-Furniture_System-Action-TinyLife-Objects-Furniture-_MLEM-Misc-Direction2_int--_bool)-exact 'TinyLife.Tools.FurniturePlacer.SelectFurniture(TinyLife.Objects.FurnitureType, TinyLife.Objects.Furniture, System.Action&lt;TinyLife.Objects.Furniture&gt;, MLEM.Misc.Direction2, int[], bool).exact') is enabled, the [preview](#TinyLife-Tools-FurniturePlacer-SelectFurniture(TinyLife-Objects-FurnitureType_TinyLife-Objects-Furniture_System-Action-TinyLife-Objects-Furniture-_MLEM-Misc-Direction2_int--_bool)-preview 'TinyLife.Tools.FurniturePlacer.SelectFurniture(TinyLife.Objects.FurnitureType, TinyLife.Objects.Furniture, System.Action&lt;TinyLife.Objects.Furniture&gt;, MLEM.Misc.Direction2, int[], bool).preview') is the exact furniture instance that will be placed. If it is false, a new instance of the given [furniture](#TinyLife-Tools-FurniturePlacer-SelectFurniture(TinyLife-Objects-FurnitureType_TinyLife-Objects-Furniture_System-Action-TinyLife-Objects-Furniture-_MLEM-Misc-Direction2_int--_bool)-furniture 'TinyLife.Tools.FurniturePlacer.SelectFurniture(TinyLife.Objects.FurnitureType, TinyLife.Objects.Furniture, System.Action&lt;TinyLife.Objects.Furniture&gt;, MLEM.Misc.Direction2, int[], bool).furniture') will be created upon placement.  
```csharp
public void SelectFurniture(TinyLife.Objects.FurnitureType furniture, TinyLife.Objects.Furniture preview, System.Action<TinyLife.Objects.Furniture> variation, MLEM.Misc.Direction2 rotation, int[] colors, bool exact=false);
```
#### Parameters
<a name='TinyLife-Tools-FurniturePlacer-SelectFurniture(TinyLife-Objects-FurnitureType_TinyLife-Objects-Furniture_System-Action-TinyLife-Objects-Furniture-_MLEM-Misc-Direction2_int--_bool)-furniture'></a>
`furniture` [FurnitureType](./FurnitureType.md 'TinyLife.Objects.FurnitureType')  
The furniture type to select  
  
<a name='TinyLife-Tools-FurniturePlacer-SelectFurniture(TinyLife-Objects-FurnitureType_TinyLife-Objects-Furniture_System-Action-TinyLife-Objects-Furniture-_MLEM-Misc-Direction2_int--_bool)-preview'></a>
`preview` [Furniture](./Furniture.md 'TinyLife.Objects.Furniture')  
An instance of the given [furniture](#TinyLife-Tools-FurniturePlacer-SelectFurniture(TinyLife-Objects-FurnitureType_TinyLife-Objects-Furniture_System-Action-TinyLife-Objects-Furniture-_MLEM-Misc-Direction2_int--_bool)-furniture 'TinyLife.Tools.FurniturePlacer.SelectFurniture(TinyLife.Objects.FurnitureType, TinyLife.Objects.Furniture, System.Action&lt;TinyLife.Objects.Furniture&gt;, MLEM.Misc.Direction2, int[], bool).furniture')  
  
<a name='TinyLife-Tools-FurniturePlacer-SelectFurniture(TinyLife-Objects-FurnitureType_TinyLife-Objects-Furniture_System-Action-TinyLife-Objects-Furniture-_MLEM-Misc-Direction2_int--_bool)-variation'></a>
`variation` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[Furniture](./Furniture.md 'TinyLife.Objects.Furniture')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
A function that represents a furniture variation to place  
  
<a name='TinyLife-Tools-FurniturePlacer-SelectFurniture(TinyLife-Objects-FurnitureType_TinyLife-Objects-Furniture_System-Action-TinyLife-Objects-Furniture-_MLEM-Misc-Direction2_int--_bool)-rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The rotation to select  
  
<a name='TinyLife-Tools-FurniturePlacer-SelectFurniture(TinyLife-Objects-FurnitureType_TinyLife-Objects-Furniture_System-Action-TinyLife-Objects-Furniture-_MLEM-Misc-Direction2_int--_bool)-colors'></a>
`colors` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The colors to select  
  
<a name='TinyLife-Tools-FurniturePlacer-SelectFurniture(TinyLife-Objects-FurnitureType_TinyLife-Objects-Furniture_System-Action-TinyLife-Objects-Furniture-_MLEM-Misc-Direction2_int--_bool)-exact'></a>
`exact` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the [preview](#TinyLife-Tools-FurniturePlacer-SelectFurniture(TinyLife-Objects-FurnitureType_TinyLife-Objects-Furniture_System-Action-TinyLife-Objects-Furniture-_MLEM-Misc-Direction2_int--_bool)-preview 'TinyLife.Tools.FurniturePlacer.SelectFurniture(TinyLife.Objects.FurnitureType, TinyLife.Objects.Furniture, System.Action&lt;TinyLife.Objects.Furniture&gt;, MLEM.Misc.Direction2, int[], bool).preview') is the exact instance that should be placed  
  
