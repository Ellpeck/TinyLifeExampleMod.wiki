#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[Action](./Action.md 'TinyLife.Actions.Action')
## Action.FindAllFreeFurniture(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory, TinyLife.Objects.FurnitureType, bool, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;, int, bool) Method
A helper method to find a set of all [Furniture](./Furniture.md 'TinyLife.Objects.Furniture') instances that are currently valid for interaction with the passed [Person](./Action-Person.md 'TinyLife.Actions.Action.Person')  
```csharp
public static System.Collections.Generic.IEnumerable<TinyLife.Objects.Furniture> FindAllFreeFurniture(TinyLife.Objects.Person person, TinyLife.Objects.ObjectCategory categories, TinyLife.Objects.FurnitureType objectSpotType=null, bool needsFreeActionSpot=true, System.Nullable<Microsoft.Xna.Framework.Vector2> position=null, int radius=32, bool allowBroken=false);
```
#### Parameters
<a name='TinyLife-Actions-Action-FindAllFreeFurniture(TinyLife-Objects-Person_TinyLife-Objects-ObjectCategory_TinyLife-Objects-FurnitureType_bool_System-Nullable-Microsoft-Xna-Framework-Vector2-_int_bool)-person'></a>
`person` [Person](./Person.md 'TinyLife.Objects.Person')  
The person that wants to start the aciton  
  
<a name='TinyLife-Actions-Action-FindAllFreeFurniture(TinyLife-Objects-Person_TinyLife-Objects-ObjectCategory_TinyLife-Objects-FurnitureType_bool_System-Nullable-Microsoft-Xna-Framework-Vector2-_int_bool)-categories'></a>
`categories` [ObjectCategory](./ObjectCategory.md 'TinyLife.Objects.ObjectCategory')  
The categories that the furniture should have  
  
<a name='TinyLife-Actions-Action-FindAllFreeFurniture(TinyLife-Objects-Person_TinyLife-Objects-ObjectCategory_TinyLife-Objects-FurnitureType_bool_System-Nullable-Microsoft-Xna-Framework-Vector2-_int_bool)-objectSpotType'></a>
`objectSpotType` [FurnitureType](./FurnitureType.md 'TinyLife.Objects.FurnitureType')  
The type of item that an object spot should be available for, or null if this is not required  
  
<a name='TinyLife-Actions-Action-FindAllFreeFurniture(TinyLife-Objects-Person_TinyLife-Objects-ObjectCategory_TinyLife-Objects-FurnitureType_bool_System-Nullable-Microsoft-Xna-Framework-Vector2-_int_bool)-needsFreeActionSpot'></a>
`needsFreeActionSpot` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the furniture returned needs a non-occupied [ActionSpot](./ActionSpot.md 'TinyLife.Objects.ActionSpot')  
  
<a name='TinyLife-Actions-Action-FindAllFreeFurniture(TinyLife-Objects-Person_TinyLife-Objects-ObjectCategory_TinyLife-Objects-FurnitureType_bool_System-Nullable-Microsoft-Xna-Framework-Vector2-_int_bool)-position'></a>
`position` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The position that we should find people around, or null to use the passed person's position  
  
<a name='TinyLife-Actions-Action-FindAllFreeFurniture(TinyLife-Objects-Person_TinyLife-Objects-ObjectCategory_TinyLife-Objects-FurnitureType_bool_System-Nullable-Microsoft-Xna-Framework-Vector2-_int_bool)-radius'></a>
`radius` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The radius that should be searched for people in, or 32 by default  
  
<a name='TinyLife-Actions-Action-FindAllFreeFurniture(TinyLife-Objects-Person_TinyLife-Objects-ObjectCategory_TinyLife-Objects-FurnitureType_bool_System-Nullable-Microsoft-Xna-Framework-Vector2-_int_bool)-allowBroken'></a>
`allowBroken` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether furniture that is [Broken](./BreakableFurniture-Broken.md 'TinyLife.Objects.BreakableFurniture.Broken') can be returned  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Furniture](./Furniture.md 'TinyLife.Objects.Furniture')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of valid furniture  
