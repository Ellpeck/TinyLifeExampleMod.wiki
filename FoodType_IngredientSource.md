#### [Tiny Life](Home 'Home')
### [TinyLife.Skills](TinyLife_Skills 'TinyLife.Skills').[FoodType](FoodType 'TinyLife.Skills.FoodType')
## FoodType.IngredientSource Enum
An enumeration of possible sources that the ingredients for a [FoodType](FoodType 'TinyLife.Skills.FoodType') can be aquired by.  
For custom food types like the base game's glasses of water, [Other](FoodType_IngredientSource#TinyLife_Skills_FoodType_IngredientSource_Other 'TinyLife.Skills.FoodType.IngredientSource.Other') should be used.  
```csharp
public enum FoodType.IngredientSource

```
#### Fields
<a name='TinyLife_Skills_FoodType_IngredientSource_Barbecue'></a>
`Barbecue` 3  
An ingredient source for objects that are created using the [TinyLife.Actions.ActionType.GrillFood](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.ActionType.GrillFood 'TinyLife.Actions.ActionType.GrillFood') action  
  
<a name='TinyLife_Skills_FoodType_IngredientSource_Fridge'></a>
`Fridge` 1  
An ingredient source for objects that are created using the [TinyLife.Actions.ActionType.GetIngredientsSingle](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.ActionType.GetIngredientsSingle 'TinyLife.Actions.ActionType.GetIngredientsSingle') and [TinyLife.Actions.ActionType.GetIngredientsFamily](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.ActionType.GetIngredientsFamily 'TinyLife.Actions.ActionType.GetIngredientsFamily') actions  
  
<a name='TinyLife_Skills_FoodType_IngredientSource_Other'></a>
`Other` 0  
An ingredient source for objects that don't match any of the other sources  
  
<a name='TinyLife_Skills_FoodType_IngredientSource_ProteinShakeMaker'></a>
`ProteinShakeMaker` 2  
An ingredient source for objects that are created using the [TinyLife.Actions.ActionType.MixProteinShake](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.ActionType.MixProteinShake 'TinyLife.Actions.ActionType.MixProteinShake') action  
  
