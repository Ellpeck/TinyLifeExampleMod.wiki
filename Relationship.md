#### [Tiny Life](Home 'Home')
### [TinyLife](TinyLife 'TinyLife')
## Relationship Class
A relationship is a connection between two [Person](Person 'TinyLife.Objects.Person') objects.  
It should be noted that a relationship is not always the same between a person and the linked [OtherPerson](Relationship#TinyLife_Relationship_OtherPerson 'TinyLife.Relationship.OtherPerson').  
What this means is that A can have a good relationship to B, but B can have a less good relationship to A.  
```csharp
public class Relationship
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Relationship  
### Constructors
<a name='TinyLife_Relationship_Relationship(TinyLife_Objects_Person_System_Guid_float_float)'></a>
## Relationship.Relationship(Person, Guid, float, float) Constructor
Creates a new relationship to the given other person  
```csharp
public Relationship(TinyLife.Objects.Person person, System.Guid otherPerson, float friendLevel=0f, float romanceLevel=0f);
```
#### Parameters
<a name='TinyLife_Relationship_Relationship(TinyLife_Objects_Person_System_Guid_float_float)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person that this relationship belongs to
  
<a name='TinyLife_Relationship_Relationship(TinyLife_Objects_Person_System_Guid_float_float)_otherPerson'></a>
`otherPerson` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The other person
  
<a name='TinyLife_Relationship_Relationship(TinyLife_Objects_Person_System_Guid_float_float)_friendLevel'></a>
`friendLevel` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The initial value for [FriendLevel](Relationship#TinyLife_Relationship_FriendLevel 'TinyLife.Relationship.FriendLevel')
  
<a name='TinyLife_Relationship_Relationship(TinyLife_Objects_Person_System_Guid_float_float)_romanceLevel'></a>
`romanceLevel` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The initial value for [RomanceLevel](Relationship#TinyLife_Relationship_RomanceLevel 'TinyLife.Relationship.RomanceLevel')
  
  
### Fields
<a name='TinyLife_Relationship_Dating'></a>
## Relationship.Dating Field
This value is set to true if this relationship is a romantic relationship  
```csharp
public bool Dating;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Relationship_Genealogy'></a>
## Relationship.Genealogy Field
The [GenealogyType](GenealogyType 'TinyLife.GenealogyType') of this relationship.  
Note that the genealogy's value works in the following direction: "I am the [Genealogy] of [OtherPerson]".  
Note that [OtherPerson](Relationship#TinyLife_Relationship_OtherPerson 'TinyLife.Relationship.OtherPerson') will always have the [GenealogyType](GenealogyType 'TinyLife.GenealogyType')'s [GetOpposite(GenealogyType)](Extensions#TinyLife_Utilities_Extensions_GetOpposite(TinyLife_GenealogyType) 'TinyLife.Utilities.Extensions.GetOpposite(TinyLife.GenealogyType)').  
```csharp
public GenealogyType Genealogy;
```
#### Field Value
[GenealogyType](GenealogyType 'TinyLife.GenealogyType')
  
<a name='TinyLife_Relationship_KnownPersonalityTypes'></a>
## Relationship.KnownPersonalityTypes Field
A set of registry names of [PersonalityType](PersonalityType 'TinyLife.PersonalityType') objects that are known about this relationship's [OtherPerson](Relationship#TinyLife_Relationship_OtherPerson 'TinyLife.Relationship.OtherPerson').  
This collection is populated by [TinyLife.Actions.ActionType.AskAboutPersonality](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.ActionType.AskAboutPersonality 'TinyLife.Actions.ActionType.AskAboutPersonality').  
```csharp
public readonly HashSet<string> KnownPersonalityTypes;
```
#### Field Value
[System.Collections.Generic.HashSet&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')
  
<a name='TinyLife_Relationship_Max'></a>
## Relationship.Max Field
The maximum value that a relationship level can have  
```csharp
public const float Max = 100000;
```
#### Field Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_Relationship_MaxRecentSocialsAmount'></a>
## Relationship.MaxRecentSocialsAmount Field
The maximum amount of social actions that are "remembered" in this relationship.  
This is equivalent to [RecentActions](Person#TinyLife_Objects_Person_RecentActions 'TinyLife.Objects.Person.RecentActions'), but related to this relationship only.  
```csharp
public const int MaxRecentSocialsAmount = 10;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='TinyLife_Relationship_PassiveFriendReduction'></a>
## Relationship.PassiveFriendReduction Field
The amount of points (out of [Max](Relationship#TinyLife_Relationship_Max 'TinyLife.Relationship.Max')) that are removed from each relationship's [FriendLevel](Relationship#TinyLife_Relationship_FriendLevel 'TinyLife.Relationship.FriendLevel') each update frame  
```csharp
public const float PassiveFriendReduction = 0.01;
```
#### Field Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_Relationship_PassiveRomanceReduction'></a>
## Relationship.PassiveRomanceReduction Field
The amount of points (out of [Max](Relationship#TinyLife_Relationship_Max 'TinyLife.Relationship.Max')) that are removed from each relationship's [RomanceLevel](Relationship#TinyLife_Relationship_RomanceLevel 'TinyLife.Relationship.RomanceLevel') each update frame  
```csharp
public const float PassiveRomanceReduction = 0.015;
```
#### Field Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
### Properties
<a name='TinyLife_Relationship_DisplayString'></a>
## Relationship.DisplayString Property
An (unlocalized) string that represents a written version of this relationship's status.  
If [Dating](Relationship#TinyLife_Relationship_Dating 'TinyLife.Relationship.Dating') is true, the string "Dating" will be returned. Otherwise, [Type](Relationship#TinyLife_Relationship_Type 'TinyLife.Relationship.Type') is returned as a string.  
```csharp
public string DisplayString { get; }
```
#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_Relationship_FriendLevel'></a>
## Relationship.FriendLevel Property
The current amount of friendship points (out of [Max](Relationship#TinyLife_Relationship_Max 'TinyLife.Relationship.Max')) that this relationship has.  
This value is automatically clamped between -[Max](Relationship#TinyLife_Relationship_Max 'TinyLife.Relationship.Max') and [Max](Relationship#TinyLife_Relationship_Max 'TinyLife.Relationship.Max').  
```csharp
public float FriendLevel { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_Relationship_FriendPercentage'></a>
## Relationship.FriendPercentage Property
The [FriendLevel](Relationship#TinyLife_Relationship_FriendLevel 'TinyLife.Relationship.FriendLevel') of this relationship, divided by [Max](Relationship#TinyLife_Relationship_Max 'TinyLife.Relationship.Max'), yielding a percentage between -1 and 1 of how good this friendship is  
```csharp
public float FriendPercentage { get; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_Relationship_OtherPerson'></a>
## Relationship.OtherPerson Property
The [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid') of the person that this relationship is linked to.  
To easily retrieve the matching [Person](Person 'TinyLife.Objects.Person') instance, see [Partner](Relationship#TinyLife_Relationship_Partner 'TinyLife.Relationship.Partner').  
```csharp
public System.Guid OtherPerson { get; set; }
```
#### Property Value
[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')
  
<a name='TinyLife_Relationship_Partner'></a>
## Relationship.Partner Property
The actual other person involved in the relationship.  
This is a computed property that returns the [Person](Person 'TinyLife.Objects.Person') on the map with the [OtherPerson](Relationship#TinyLife_Relationship_OtherPerson 'TinyLife.Relationship.OtherPerson') id.  
```csharp
public TinyLife.Objects.Person Partner { get; }
```
#### Property Value
[Person](Person 'TinyLife.Objects.Person')
  
<a name='TinyLife_Relationship_RomanceLevel'></a>
## Relationship.RomanceLevel Property
The current amount of romance points (out of [Max](Relationship#TinyLife_Relationship_Max 'TinyLife.Relationship.Max')) that this relationship has.  
This value is automatically clamped between 0 and [Max](Relationship#TinyLife_Relationship_Max 'TinyLife.Relationship.Max').  
Note that, for aromantic people, getting and setting this value always gets and sets [FriendLevel](Relationship#TinyLife_Relationship_FriendLevel 'TinyLife.Relationship.FriendLevel') instead.  
```csharp
public float RomanceLevel { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_Relationship_RomancePercentage'></a>
## Relationship.RomancePercentage Property
The [RomanceLevel](Relationship#TinyLife_Relationship_RomanceLevel 'TinyLife.Relationship.RomanceLevel') of this relationship, divided by [Max](Relationship#TinyLife_Relationship_Max 'TinyLife.Relationship.Max'), yielding a percentage between 0 and 1 of how good this relationship's romance level is  
```csharp
public float RomancePercentage { get; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_Relationship_Type'></a>
## Relationship.Type Property
The [RelationshipType](RelationshipType 'TinyLife.RelationshipType') that this relationship has, based on the current [FriendLevel](Relationship#TinyLife_Relationship_FriendLevel 'TinyLife.Relationship.FriendLevel').  
```csharp
public TinyLife.RelationshipType Type { get; }
```
#### Property Value
[RelationshipType](RelationshipType 'TinyLife.RelationshipType')
  
### Methods
<a name='TinyLife_Relationship_AddRecentSocial(TinyLife_Actions_ActionType)'></a>
## Relationship.AddRecentSocial(ActionType) Method
Adds the given action to the list of recent social actions for this relationship.  
If the list's length exceeds [MaxRecentSocialsAmount](Relationship#TinyLife_Relationship_MaxRecentSocialsAmount 'TinyLife.Relationship.MaxRecentSocialsAmount'), the least recent socials will be removed.  
Note that this method is automatically invoked in [Evaluate(SocialAction)](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_Evaluate(TinyLife_Actions_SocialAction) 'TinyLife.Actions.TalkAction.TalkSettings.Evaluate(TinyLife.Actions.SocialAction)').  
```csharp
public void AddRecentSocial(TinyLife.Actions.ActionType action);
```
#### Parameters
<a name='TinyLife_Relationship_AddRecentSocial(TinyLife_Actions_ActionType)_action'></a>
`action` [ActionType](ActionType 'TinyLife.Actions.ActionType')  
The action to add to the recent socials list
  
  
<a name='TinyLife_Relationship_GetRecentSocialAmount(TinyLife_Actions_ActionType)'></a>
## Relationship.GetRecentSocialAmount(ActionType) Method
Returns the amount of times that the given [ActionType](ActionType 'TinyLife.Actions.ActionType') has been used out of the last [MaxRecentSocialsAmount](Relationship#TinyLife_Relationship_MaxRecentSocialsAmount 'TinyLife.Relationship.MaxRecentSocialsAmount') social actions in this relationship  
```csharp
public int GetRecentSocialAmount(TinyLife.Actions.ActionType action);
```
#### Parameters
<a name='TinyLife_Relationship_GetRecentSocialAmount(TinyLife_Actions_ActionType)_action'></a>
`action` [ActionType](ActionType 'TinyLife.Actions.ActionType')  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='TinyLife_Relationship_GetSocialEffectiveness(TinyLife_Actions_ActionType)'></a>
## Relationship.GetSocialEffectiveness(ActionType) Method
Returns the effectiveness percentage that the given [ActionType](ActionType 'TinyLife.Actions.ActionType') has right now, based on the amount of times that it has been used previously.  
In [TalkAction](TalkAction 'TinyLife.Actions.TalkAction'), this effectiveness is used to reduce the friendship and romance gain based on the "boringness" of an action.  
```csharp
public float GetSocialEffectiveness(TinyLife.Actions.ActionType action);
```
#### Parameters
<a name='TinyLife_Relationship_GetSocialEffectiveness(TinyLife_Actions_ActionType)_action'></a>
`action` [ActionType](ActionType 'TinyLife.Actions.ActionType')  
The action whose effectiveness to query
  
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The social effectiveness, which is a percentage between 0 and 1
  
<a name='TinyLife_Relationship_Validate(TinyLife_Objects_Person)'></a>
## Relationship.Validate(Person) Method
Validates this relationship, setting its internal person reference to the given [Person](Person 'TinyLife.Objects.Person').  
This method is automatically called for all of their relationships in [Validate()](Person#TinyLife_Objects_Person_Validate() 'TinyLife.Objects.Person.Validate()').  
```csharp
public bool Validate(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_Relationship_Validate(TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person that this relationship belongs to
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True
  
