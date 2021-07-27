#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife_World 'TinyLife.World')
## LotEmployment Class
A lot employment is a job that a [Person](Person 'TinyLife.Objects.Person') executes somewhat perpetually.   
A person with a [LotEmployment](Person#TinyLife_Objects_Person_LotEmployment 'TinyLife.Objects.Person.LotEmployment') does not live on a [Lot](Lot 'TinyLife.World.Lot') or in a [Household](Household 'TinyLife.World.Household'), but instead either works at their lot employment or "leaves the city" through an [TinyLife.Actions.BeAwayFromLotEmploymentAction](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.BeAwayFromLotEmploymentAction 'TinyLife.Actions.BeAwayFromLotEmploymentAction').  
Lot employments can be added to lots using [Employments](LotType#TinyLife_World_LotType_Employments 'TinyLife.World.LotType.Employments') or to a map using [MapWideEmployments](LotEmployment#TinyLife_World_LotEmployment_MapWideEmployments 'TinyLife.World.LotEmployment.MapWideEmployments').  
```csharp
public class LotEmployment
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; LotEmployment  
### Constructors
<a name='TinyLife_World_LotEmployment_LotEmployment(string_MonoGame_Extended_Range_int__TinyLife_Actions_ActionType__)'></a>
## LotEmployment.LotEmployment(string, Range&lt;int&gt;, ActionType[]) Constructor
Creates a new lot employment with the given settings  
```csharp
public LotEmployment(string name, MonoGame.Extended.Range<int> workHours, params TinyLife.Actions.ActionType[] actions);
```
#### Parameters
<a name='TinyLife_World_LotEmployment_LotEmployment(string_MonoGame_Extended_Range_int__TinyLife_Actions_ActionType__)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The lot employment's name
  
<a name='TinyLife_World_LotEmployment_LotEmployment(string_MonoGame_Extended_Range_int__TinyLife_Actions_ActionType__)_workHours'></a>
`workHours` [MonoGame.Extended.Range&lt;](https://docs.microsoft.com/en-us/dotnet/api/MonoGame.Extended.Range-1 'MonoGame.Extended.Range`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/MonoGame.Extended.Range-1 'MonoGame.Extended.Range`1')  
The lot employment's work hours
  
<a name='TinyLife_World_LotEmployment_LotEmployment(string_MonoGame_Extended_Range_int__TinyLife_Actions_ActionType__)_actions'></a>
`actions` [ActionType](ActionType 'TinyLife.Actions.ActionType')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The actions that lot employees should execute
  
  
### Fields
<a name='TinyLife_World_LotEmployment_Actions'></a>
## LotEmployment.Actions Field
A set of [ActionType](ActionType 'TinyLife.Actions.ActionType') instances that a person working in this employment should execute.  
Using actions with the [Nothing](ObjectCategory#TinyLife_Objects_ObjectCategory_Nothing 'TinyLife.Objects.ObjectCategory.Nothing') category will cause any instances of the action to act as if they had the [Self](ObjectCategory#TinyLife_Objects_ObjectCategory_Self 'TinyLife.Objects.ObjectCategory.Self') category instead.  
```csharp
public readonly ActionType[] Actions;
```
#### Field Value
[ActionType](ActionType 'TinyLife.Actions.ActionType')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='TinyLife_World_LotEmployment_MapWideEmployments'></a>
## LotEmployment.MapWideEmployments Field
A list of lot employments that are map-wide, that is, that aren't bound to a [Lot](Lot 'TinyLife.World.Lot').  
To add more map-wide lot employments, just add additional entries to this list.  
```csharp
public static readonly List<LotEmployment> MapWideEmployments;
```
#### Field Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[LotEmployment](LotEmployment 'TinyLife.World.LotEmployment')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='TinyLife_World_LotEmployment_Name'></a>
## LotEmployment.Name Field
The name of this lot employment  
```csharp
public readonly string Name;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_World_LotEmployment_WorkHours'></a>
## LotEmployment.WorkHours Field
The range of hours that this lot employment is active in.  
During times outside of these hours, people with this employment will automatically enqueue and execute a [TinyLife.Actions.BeAwayFromLotEmploymentAction](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.BeAwayFromLotEmploymentAction 'TinyLife.Actions.BeAwayFromLotEmploymentAction').  
```csharp
public readonly Range<int> WorkHours;
```
#### Field Value
[MonoGame.Extended.Range&lt;](https://docs.microsoft.com/en-us/dotnet/api/MonoGame.Extended.Range-1 'MonoGame.Extended.Range`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/MonoGame.Extended.Range-1 'MonoGame.Extended.Range`1')
  
### Properties
<a name='TinyLife_World_LotEmployment_IsFinished'></a>
## LotEmployment.IsFinished Property
A function that can be used to finish the lot employment's work hours before the current time is outside of [WorkHours](LotEmployment#TinyLife_World_LotEmployment_WorkHours 'TinyLife.World.LotEmployment.WorkHours').  
This is used by the mail carrier to make them stop working once all mail is delivered.  
```csharp
public System.Func<TinyLife.Objects.Person,bool> IsFinished { get; set; }
```
#### Property Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Person](Person 'TinyLife.Objects.Person')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')
  
### Methods
<a name='TinyLife_World_LotEmployment_GetCurrentPerson(TinyLife_World_Map_TinyLife_World_Lot)'></a>
## LotEmployment.GetCurrentPerson(Map, Lot) Method
Returns the [Person](Person 'TinyLife.Objects.Person') that is currently in charge of this lot employment  
To check for [MapWideEmployments](LotEmployment#TinyLife_World_LotEmployment_MapWideEmployments 'TinyLife.World.LotEmployment.MapWideEmployments'), a null lot can be passed.  
```csharp
public TinyLife.Objects.Person GetCurrentPerson(TinyLife.World.Map map, TinyLife.World.Lot lot);
```
#### Parameters
<a name='TinyLife_World_LotEmployment_GetCurrentPerson(TinyLife_World_Map_TinyLife_World_Lot)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map
  
<a name='TinyLife_World_LotEmployment_GetCurrentPerson(TinyLife_World_Map_TinyLife_World_Lot)_lot'></a>
`lot` [Lot](Lot 'TinyLife.World.Lot')  
The lot, or null for a [MapWideEmployments](LotEmployment#TinyLife_World_LotEmployment_MapWideEmployments 'TinyLife.World.LotEmployment.MapWideEmployments') entry
  
#### Returns
[Person](Person 'TinyLife.Objects.Person')  
The person that currently works in this lot employment, or null if there is none
  
