#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife_World 'TinyLife.World')
## LotType Class
A lot type is data for a [Lot](Lot 'TinyLife.World.Lot') that determines the required furniture on the lot as well as whether the lot is residential or not.  
Additionally, custom lot types can define different reasons and interactions for [Person](Person 'TinyLife.Objects.Person') objects to visit lots of the type.  
```csharp
public class LotType
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; LotType  
### Fields
<a name='TinyLife_World_LotType_GetVisitPriority'></a>
## LotType.GetVisitPriority Field
A function that returns, for a [Lot](Lot 'TinyLife.World.Lot') with this lot type, and a [Person](Person 'TinyLife.Objects.Person') trying ot visit the lot, how likely it is for the lot to be chosen.  
The higher the return value is, the more likely it is for this lot to be chosen.  
For reference, the "Park" lot type always returns 200.  
```csharp
public readonly Func<Lot,Person,int> GetVisitPriority;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[Lot](Lot 'TinyLife.World.Lot')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[Person](Person 'TinyLife.Objects.Person')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')
  
<a name='TinyLife_World_LotType_IsResidential'></a>
## LotType.IsResidential Field
Whether this lot is residential.  
A residential lot is one that [Household](Household 'TinyLife.World.Household')s can move into.  
```csharp
public readonly bool IsResidential;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_World_LotType_Name'></a>
## LotType.Name Field
The name of this lot type  
```csharp
public readonly string Name;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_World_LotType_RequiredFurniture'></a>
## LotType.RequiredFurniture Field
A set of furniture that is required on the lot.  
Each entry determines the [Furniture](Furniture 'TinyLife.Objects.Furniture') required, as well as the amount of that item that is required on the lot and an unlocalized display name for the requirement.  
```csharp
public readonly (Predicate<Furniture>,int,string)[] RequiredFurniture;
```
#### Field Value
[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Predicate&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')[Furniture](Furniture 'TinyLife.Objects.Furniture')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='TinyLife_World_LotType_Types'></a>
## LotType.Types Field
A registry for all [LotType](LotType 'TinyLife.World.LotType') objects that the game and mods define  
```csharp
public static readonly IDictionary<string,LotType> Types;
```
#### Field Value
[System.Collections.Generic.IDictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[LotType](LotType 'TinyLife.World.LotType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')
  
### Properties
<a name='TinyLife_World_LotType_Employments'></a>
## LotType.Employments Property
A set of [LotEmployment](LotEmployment 'TinyLife.World.LotEmployment') instances that this lot requires to keep running.  
Players have the ability to add people from their exported households to work in a lot employment position.  
```csharp
public TinyLife.World.LotEmployment[] Employments { get; set; }
```
#### Property Value
[LotEmployment](LotEmployment 'TinyLife.World.LotEmployment')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
### Methods
<a name='TinyLife_World_LotType_GetGroupVisitPriority(TinyLife_World_Lot_int)'></a>
## LotType.GetGroupVisitPriority(Lot, int) Method
A helper method intended to be used with [GetVisitPriority](LotType#TinyLife_World_LotType_GetVisitPriority 'TinyLife.World.LotType.GetVisitPriority') that increases the passed visit priority if there are already other people on the lot.  
This method should be used for public lots to increase the likelihood of additional people visiting if the player visits the lot.  
```csharp
public static int GetGroupVisitPriority(TinyLife.World.Lot lot, int basePriority);
```
#### Parameters
<a name='TinyLife_World_LotType_GetGroupVisitPriority(TinyLife_World_Lot_int)_lot'></a>
`lot` [Lot](Lot 'TinyLife.World.Lot')  
The lot whose visit priority to query
  
<a name='TinyLife_World_LotType_GetGroupVisitPriority(TinyLife_World_Lot_int)_basePriority'></a>
`basePriority` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The base visit priority that the lot should have if no one is there already
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
A visit priority affected by the amount of people on the lot
  
<a name='TinyLife_World_LotType_Register(TinyLife_World_LotType)'></a>
## LotType.Register(LotType) Method
Registers a new lot type to the [Types](LotType#TinyLife_World_LotType_Types 'TinyLife.World.LotType.Types') registry  
```csharp
public static void Register(TinyLife.World.LotType type);
```
#### Parameters
<a name='TinyLife_World_LotType_Register(TinyLife_World_LotType)_type'></a>
`type` [LotType](LotType 'TinyLife.World.LotType')  
The lot type to register
  
  
