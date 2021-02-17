#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Skills](./TinyLife-Skills.md 'TinyLife.Skills')
## FoodType Class
A food type is a type of dish that can be cooked using [TinyLife.Actions.ActionType.GetIngredients](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.ActionType.GetIngredients 'TinyLife.Actions.ActionType.GetIngredients').  
Food types store information such as their name and texture, but also the cooking level that is required to make them.  
Food types are registered using [Register(TinyLife.Skills.FoodType)](./FoodType-Register(FoodType).md 'TinyLife.Skills.FoodType.Register(TinyLife.Skills.FoodType)').  
```csharp
public class FoodType
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; FoodType  
### Constructors
- [FoodType(string, int, int, int, bool)](./FoodType-FoodType(string_int_int_int_bool).md 'TinyLife.Skills.FoodType.FoodType(string, int, int, int, bool)')
### Fields
- [FoodAmount](./FoodType-FoodAmount.md 'TinyLife.Skills.FoodType.FoodAmount')
- [Name](./FoodType-Name.md 'TinyLife.Skills.FoodType.Name')
- [NeedsCooking](./FoodType-NeedsCooking.md 'TinyLife.Skills.FoodType.NeedsCooking')
- [Price](./FoodType-Price.md 'TinyLife.Skills.FoodType.Price')
- [RequiredCookingLevel](./FoodType-RequiredCookingLevel.md 'TinyLife.Skills.FoodType.RequiredCookingLevel')
- [Texture](./FoodType-Texture.md 'TinyLife.Skills.FoodType.Texture')
- [Types](./FoodType-Types.md 'TinyLife.Skills.FoodType.Types')
### Properties
- [DisplayName](./FoodType-DisplayName.md 'TinyLife.Skills.FoodType.DisplayName')
### Methods
- [Register(TinyLife.Skills.FoodType)](./FoodType-Register(FoodType).md 'TinyLife.Skills.FoodType.Register(TinyLife.Skills.FoodType)')
