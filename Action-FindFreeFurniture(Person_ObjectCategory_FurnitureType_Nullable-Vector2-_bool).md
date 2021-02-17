#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[Action](./Action.md 'TinyLife.Actions.Action')
## Action.FindFreeFurniture(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory, TinyLife.Objects.FurnitureType, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;, bool) Method
A helper method to find the best [Furniture](./Furniture.md 'TinyLife.Objects.Furniture') instance to interact with based on the given data.  
Note that this method always returns a [ActionInfo](./ActionInfo.md 'TinyLife.Actions.ActionInfo') related to the first result from [FindAllFreeFurniture(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory, TinyLife.Objects.FurnitureType, bool, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;, int, bool)](./Action-FindAllFreeFurniture(Person_ObjectCategory_FurnitureType_bool_Nullable-Vector2-_int_bool).md 'TinyLife.Actions.Action.FindAllFreeFurniture(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory, TinyLife.Objects.FurnitureType, bool, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;, int, bool)').  
```csharp
public static TinyLife.Actions.ActionInfo FindFreeFurniture(TinyLife.Objects.Person person, TinyLife.Objects.ObjectCategory categories, TinyLife.Objects.FurnitureType objectSpotType=null, System.Nullable<Microsoft.Xna.Framework.Vector2> position=null, bool allowBroken=false);
```
#### Parameters
<a name='TinyLife-Actions-Action-FindFreeFurniture(TinyLife-Objects-Person_TinyLife-Objects-ObjectCategory_TinyLife-Objects-FurnitureType_System-Nullable-Microsoft-Xna-Framework-Vector2-_bool)-person'></a>
`person` [Person](./Person.md 'TinyLife.Objects.Person')  
The person that wants to start the aciton  
  
<a name='TinyLife-Actions-Action-FindFreeFurniture(TinyLife-Objects-Person_TinyLife-Objects-ObjectCategory_TinyLife-Objects-FurnitureType_System-Nullable-Microsoft-Xna-Framework-Vector2-_bool)-categories'></a>
`categories` [ObjectCategory](./ObjectCategory.md 'TinyLife.Objects.ObjectCategory')  
The categories that the furniture should have  
  
<a name='TinyLife-Actions-Action-FindFreeFurniture(TinyLife-Objects-Person_TinyLife-Objects-ObjectCategory_TinyLife-Objects-FurnitureType_System-Nullable-Microsoft-Xna-Framework-Vector2-_bool)-objectSpotType'></a>
`objectSpotType` [FurnitureType](./FurnitureType.md 'TinyLife.Objects.FurnitureType')  
The type of item that an object spot should be available for, or null if this is not required  
  
<a name='TinyLife-Actions-Action-FindFreeFurniture(TinyLife-Objects-Person_TinyLife-Objects-ObjectCategory_TinyLife-Objects-FurnitureType_System-Nullable-Microsoft-Xna-Framework-Vector2-_bool)-position'></a>
`position` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The position that we should find people around, or null to use the passed person's position  
  
<a name='TinyLife-Actions-Action-FindFreeFurniture(TinyLife-Objects-Person_TinyLife-Objects-ObjectCategory_TinyLife-Objects-FurnitureType_System-Nullable-Microsoft-Xna-Framework-Vector2-_bool)-allowBroken'></a>
`allowBroken` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether furniture that is [Broken](./BreakableFurniture-Broken.md 'TinyLife.Objects.BreakableFurniture.Broken') can be returned  
  
#### Returns
[ActionInfo](./ActionInfo.md 'TinyLife.Actions.ActionInfo')  
An action info for the best furniture, or null if there is none  
