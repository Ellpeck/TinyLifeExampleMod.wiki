#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife_World 'TinyLife.World').[LotEmployment](LotEmployment 'TinyLife.World.LotEmployment')
## LotEmployment.Instance Class
An instance of a [LotEmployment](LotEmployment 'TinyLife.World.LotEmployment').  
This is used by [LotEmployment](Person#TinyLife_Objects_Person_LotEmployment 'TinyLife.Objects.Person.LotEmployment') to store additional info about their employment.  
```csharp
public class LotEmployment.Instance
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Instance  
### Constructors
<a name='TinyLife_World_LotEmployment_Instance_Instance(TinyLife_Objects_Person_TinyLife_World_Lot_TinyLife_World_LotEmployment)'></a>
## LotEmployment.Instance.Instance(Person, Lot, LotEmployment) Constructor
Creates a new lot employment instance with the given settings  
```csharp
public Instance(TinyLife.Objects.Person person, TinyLife.World.Lot employmentLot, TinyLife.World.LotEmployment type);
```
#### Parameters
<a name='TinyLife_World_LotEmployment_Instance_Instance(TinyLife_Objects_Person_TinyLife_World_Lot_TinyLife_World_LotEmployment)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person to be employed
  
<a name='TinyLife_World_LotEmployment_Instance_Instance(TinyLife_Objects_Person_TinyLife_World_Lot_TinyLife_World_LotEmployment)_employmentLot'></a>
`employmentLot` [Lot](Lot 'TinyLife.World.Lot')  
The lot to be employed on, or null for a [MapWideEmployments](LotEmployment#TinyLife_World_LotEmployment_MapWideEmployments 'TinyLife.World.LotEmployment.MapWideEmployments') entry
  
<a name='TinyLife_World_LotEmployment_Instance_Instance(TinyLife_Objects_Person_TinyLife_World_Lot_TinyLife_World_LotEmployment)_type'></a>
`type` [LotEmployment](LotEmployment 'TinyLife.World.LotEmployment')  
The lot employment
  
  
### Properties
<a name='TinyLife_World_LotEmployment_Instance_Lot'></a>
## LotEmployment.Instance.Lot Property
The lot that this employment is active on  
```csharp
public TinyLife.World.Lot Lot { get; }
```
#### Property Value
[Lot](Lot 'TinyLife.World.Lot')
  
<a name='TinyLife_World_LotEmployment_Instance_Type'></a>
## LotEmployment.Instance.Type Property
The underlying [LotEmployment](LotEmployment 'TinyLife.World.LotEmployment') type of this instance  
```csharp
public TinyLife.World.LotEmployment Type { get; }
```
#### Property Value
[LotEmployment](LotEmployment 'TinyLife.World.LotEmployment')
  
### Methods
<a name='TinyLife_World_LotEmployment_Instance_ShouldWorkRightNow()'></a>
## LotEmployment.Instance.ShouldWorkRightNow() Method
Returns whether the [CurrentTime](GameImpl#TinyLife_GameImpl_CurrentTime 'TinyLife.GameImpl.CurrentTime') is in range of this [LotEmployment](LotEmployment 'TinyLife.World.LotEmployment')'s work hours and it is not [IsFinished](LotEmployment#TinyLife_World_LotEmployment_IsFinished 'TinyLife.World.LotEmployment.IsFinished')
```csharp
public bool ShouldWorkRightNow();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether work needs to be done right now
  
<a name='TinyLife_World_LotEmployment_Instance_Validate(TinyLife_Objects_Person)'></a>
## LotEmployment.Instance.Validate(Person) Method
This method is called when this object is loaded from disk.  
Returning false on this method causes the object to be removed from the map.  
```csharp
public bool Validate(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_World_LotEmployment_Instance_Validate(TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person to validate this lot employment for
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
false if the object is not valid, true otherwise
  
