#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife_World 'TinyLife.World')
## Household Class
A household is a set of [Person](Person 'TinyLife.Objects.Person') instances that live together on the same [Lot](Household#TinyLife_World_Household_Lot 'TinyLife.World.Household.Lot')
```csharp
public class Household : MLEM.Misc.GenericDataHolder
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; Household  
### Constructors
<a name='TinyLife_World_Household_Household(TinyLife_World_Map_TinyLife_World_Lot)'></a>
## Household.Household(Map, Lot) Constructor
Creates a new household on the given map and lot  
```csharp
public Household(TinyLife.World.Map map, TinyLife.World.Lot lot);
```
#### Parameters
<a name='TinyLife_World_Household_Household(TinyLife_World_Map_TinyLife_World_Lot)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map that this household is on
  
<a name='TinyLife_World_Household_Household(TinyLife_World_Map_TinyLife_World_Lot)_lot'></a>
`lot` [Lot](Lot 'TinyLife.World.Lot')  
The lot that this household should own (can be null)
  
  
### Fields
<a name='TinyLife_World_Household_ClothesStorage'></a>
## Household.ClothesStorage Field
This household's clothing storage, which is a set of [WornClothes](WornClothes 'TinyLife.Objects.WornClothes') that are not currently being worn by any members, but that are owned by this household  
```csharp
public readonly HashSet<WornClothes> ClothesStorage;
```
#### Field Value
[System.Collections.Generic.HashSet&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')[WornClothes](WornClothes 'TinyLife.Objects.WornClothes')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')
  
<a name='TinyLife_World_Household_FurnitureStorage'></a>
## Household.FurnitureStorage Field
This household's furniture storage, which is a set of [Furniture](Furniture 'TinyLife.Objects.Furniture') items that are not placed, but owned by this household  
```csharp
public readonly HashSet<Furniture> FurnitureStorage;
```
#### Field Value
[System.Collections.Generic.HashSet&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')[Furniture](Furniture 'TinyLife.Objects.Furniture')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')
  
<a name='TinyLife_World_Household_UnopenedMail'></a>
## Household.UnopenedMail Field
A list of [Mail](Mail 'TinyLife.World.Mail') instances that is yet to be opened.  
When a mail carrier delivers mail, it is automatically added to this list.  
```csharp
public readonly List<Mail> UnopenedMail;
```
#### Field Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[Mail](Mail 'TinyLife.World.Mail')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
### Properties
<a name='TinyLife_World_Household_IsCurrent'></a>
## Household.IsCurrent Property
A property that indicates whether or not this household is the same as [CurrentHousehold](GameImpl#TinyLife_GameImpl_CurrentHousehold 'TinyLife.GameImpl.CurrentHousehold')
```csharp
public bool IsCurrent { get; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_World_Household_Lot'></a>
## Household.Lot Property
The [Lot](Household#TinyLife_World_Household_Lot 'TinyLife.World.Household.Lot') that this household lives on.  
For exported households, this might be null.  
```csharp
public TinyLife.World.Lot Lot { get; }
```
#### Property Value
[Lot](Lot 'TinyLife.World.Lot')
  
<a name='TinyLife_World_Household_Members'></a>
## Household.Members Property
The [Person](Person 'TinyLife.Objects.Person') instances that are members of this household  
```csharp
public System.Collections.Generic.IEnumerable<TinyLife.Objects.Person> Members { get; }
```
#### Property Value
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Person](Person 'TinyLife.Objects.Person')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')
  
<a name='TinyLife_World_Household_Money'></a>
## Household.Money Property
The money that this household has, rounded by two digits after the decimal point  
```csharp
public float Money { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_World_Household_Name'></a>
## Household.Name Property
The name of this household.  
The name of a household is the [LastName](Person#TinyLife_Objects_Person_LastName 'TinyLife.Objects.Person.LastName') that most people in this household have.  
```csharp
public string Name { get; }
```
#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
### Methods
<a name='TinyLife_World_Household_Add(TinyLife_Objects_Person)'></a>
## Household.Add(Person) Method
Adds the given person to this household  
```csharp
public void Add(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_World_Household_Add(TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person to add
  
  
<a name='TinyLife_World_Household_AreUtilitiesDisabled(System_Nullable_System_TimeSpan_)'></a>
## Household.AreUtilitiesDisabled(Nullable&lt;TimeSpan&gt;) Method
Returns whether power and water should currently be considered disabled for the [Lot](Household#TinyLife_World_Household_Lot 'TinyLife.World.Household.Lot') that this household is on.  
This method returns true when [UnopenedMail](Household#TinyLife_World_Household_UnopenedMail 'TinyLife.World.Household.UnopenedMail') has contained a [BillsMail](BillsMail 'TinyLife.World.BillsMail') for three or more in-game days.  
```csharp
public bool AreUtilitiesDisabled(System.Nullable<System.TimeSpan> time=null);
```
#### Parameters
<a name='TinyLife_World_Household_AreUtilitiesDisabled(System_Nullable_System_TimeSpan_)_time'></a>
`time` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The current time, or null to default to [CurrentTime](GameImpl#TinyLife_GameImpl_CurrentTime 'TinyLife.GameImpl.CurrentTime')
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether utilites are disabled
  
<a name='TinyLife_World_Household_Export()'></a>
## Household.Export() Method
Exports this household's data into an [ExportedHousehold](ExportedHousehold 'TinyLife.World.ExportedHousehold'), which can be saved to disk independently of the [Map](Map 'TinyLife.World.Map') that this household is on.  
```csharp
public TinyLife.World.ExportedHousehold Export();
```
#### Returns
[ExportedHousehold](ExportedHousehold 'TinyLife.World.ExportedHousehold')  
An exported household
  
<a name='TinyLife_World_Household_GetAverageFriendshipTo(TinyLife_Objects_Person)'></a>
## Household.GetAverageFriendshipTo(Person) Method
Returns the average friendship level that the given [Person](Person 'TinyLife.Objects.Person') has with members of this lot.  
This method returns an averaged value of the [FriendLevel](Relationship#TinyLife_Relationship_FriendLevel 'TinyLife.Relationship.FriendLevel') that this person has towards each member of this lot.  
```csharp
public float GetAverageFriendshipTo(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_World_Household_GetAverageFriendshipTo(TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person to query
  
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The average friendship level, out of [Max](Relationship#TinyLife_Relationship_Max 'TinyLife.Relationship.Max')
  
<a name='TinyLife_World_Household_HasMember(System_Guid)'></a>
## Household.HasMember(Guid) Method
Returns whether the given person [Id](MapObject#TinyLife_Objects_MapObject_Id 'TinyLife.Objects.MapObject.Id') is a part of this household  
```csharp
public bool HasMember(System.Guid person);
```
#### Parameters
<a name='TinyLife_World_Household_HasMember(System_Guid)_person'></a>
`person` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The unique id of the person to query
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if the person is part of this household, false otherwise
  
<a name='TinyLife_World_Household_Import(TinyLife_World_ExportedHousehold)'></a>
## Household.Import(ExportedHousehold) Method
Imports the given [ExportedHousehold](ExportedHousehold 'TinyLife.World.ExportedHousehold') into this household.  
Note that existing [Members](Household#TinyLife_World_Household_Members 'TinyLife.World.Household.Members') are not removed or replaced beforehand.  
```csharp
public void Import(TinyLife.World.ExportedHousehold household);
```
#### Parameters
<a name='TinyLife_World_Household_Import(TinyLife_World_ExportedHousehold)_household'></a>
`household` [ExportedHousehold](ExportedHousehold 'TinyLife.World.ExportedHousehold')  
The household to import
  
  
<a name='TinyLife_World_Household_IsLotVisible(TinyLife_World_Lot)'></a>
## Household.IsLotVisible(Lot) Method
Returns whether the given lot is considered visible to this household  
Note that passing this household's [Lot](Household#TinyLife_World_Household_Lot 'TinyLife.World.Household.Lot') will always cause this method to return true.  
```csharp
public bool IsLotVisible(TinyLife.World.Lot lot);
```
#### Parameters
<a name='TinyLife_World_Household_IsLotVisible(TinyLife_World_Lot)_lot'></a>
`lot` [Lot](Lot 'TinyLife.World.Lot')  
The lot to query
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the lot is visible
  
<a name='TinyLife_World_Household_MarkLotNonVisible(TinyLife_World_Lot)'></a>
## Household.MarkLotNonVisible(Lot) Method
Marks a lot non-visible if it's currently visible.  
```csharp
public void MarkLotNonVisible(TinyLife.World.Lot lot);
```
#### Parameters
<a name='TinyLife_World_Household_MarkLotNonVisible(TinyLife_World_Lot)_lot'></a>
`lot` [Lot](Lot 'TinyLife.World.Lot')  
The lot to remove visibility for
  
  
<a name='TinyLife_World_Household_MarkLotVisible(TinyLife_World_Lot)'></a>
## Household.MarkLotVisible(Lot) Method
Marks the given lot as visible for members of this household.  
[VisitLot(Lot)](Person#TinyLife_Objects_Person_VisitLot(TinyLife_World_Lot) 'TinyLife.Objects.Person.VisitLot(TinyLife.World.Lot)') should be used in favor of this method in most cases.  
By default, visibility lasts for 30 seconds of real time.  
```csharp
public void MarkLotVisible(TinyLife.World.Lot lot);
```
#### Parameters
<a name='TinyLife_World_Household_MarkLotVisible(TinyLife_World_Lot)_lot'></a>
`lot` [Lot](Lot 'TinyLife.World.Lot')  
The lot to mark as visible
  
  
<a name='TinyLife_World_Household_Remove(TinyLife_Objects_Person)'></a>
## Household.Remove(Person) Method
Removes the given person from this household, if they're part of it  
```csharp
public void Remove(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_World_Household_Remove(TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person to remove
  
  
<a name='TinyLife_World_Household_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)'></a>
## Household.Update(GameTime, TimeSpan, GameSpeed) Method
Updates this household, ticking down the lot visibility times  
```csharp
public void Update(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife_World_Household_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time
  
<a name='TinyLife_World_Household_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time passed in game
  
<a name='TinyLife_World_Household_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's speed
  
  
<a name='TinyLife_World_Household_Validate(TinyLife_World_Map)'></a>
## Household.Validate(Map) Method
This method is called when this object is loaded from disk.  
```csharp
public bool Validate(TinyLife.World.Map map);
```
#### Parameters
<a name='TinyLife_World_Household_Validate(TinyLife_World_Map)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
false if the object is not valid, true otherwise
  
