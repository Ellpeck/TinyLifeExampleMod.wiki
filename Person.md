#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife_Objects 'TinyLife.Objects')
## Person Class
A person is a [MapObject](MapObject 'TinyLife.Objects.MapObject') placed on a [Map](Map 'TinyLife.World.Map') that represents a person.  
It stores its actions, clothes, data and movement.  
```csharp
public class Person : TinyLife.Objects.MapObject,
TinyLife.Objects.IUpdatingObject
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [MapObject](MapObject 'TinyLife.Objects.MapObject') &#129106; Person  

Implements [IUpdatingObject](IUpdatingObject 'TinyLife.Objects.IUpdatingObject')  
### Constructors
<a name='TinyLife_Objects_Person_Person(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)'></a>
## Person.Person(Map, Vector2) Constructor
Creates a new person with the given settings  
```csharp
public Person(TinyLife.World.Map map, Microsoft.Xna.Framework.Vector2 position);
```
#### Parameters
<a name='TinyLife_Objects_Person_Person(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map to place this person on
  
<a name='TinyLife_Objects_Person_Person(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_position'></a>
`position` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position to place this person on
  
  
### Fields
<a name='TinyLife_Objects_Person_ActionQueue'></a>
## Person.ActionQueue Field
The actions that are currently enqueued to be executed by this person.  
Each entry is the action that is enqueued along with a boolean value that represents whether this action was started automatically (true) or manually (false).  
Use [EnqueueAction(ActionType, ActionInfo, bool, Nullable&lt;ActionVariety&gt;, bool, bool)](Person#TinyLife_Objects_Person_EnqueueAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo_bool_System_Nullable_TinyLife_Actions_ActionVariety__bool_bool) 'TinyLife.Objects.Person.EnqueueAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo, bool, System.Nullable&lt;TinyLife.Actions.ActionVariety&gt;, bool, bool)') and [CancelAction(Action, Action, bool)](Person#TinyLife_Objects_Person_CancelAction(TinyLife_Actions_Action_TinyLife_Actions_Action_bool) 'TinyLife.Objects.Person.CancelAction(TinyLife.Actions.Action, TinyLife.Actions.Action, bool)') to modify this list.  
```csharp
public readonly List<(Action,bool)> ActionQueue;
```
#### Field Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[Action](Action 'TinyLife.Actions.Action')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='TinyLife_Objects_Person_AnimateHeldObject'></a>
## Person.AnimateHeldObject Field
Whether or not the [GetHeldObject&lt;T&gt;()](Person#TinyLife_Objects_Person_GetHeldObject_T_() 'TinyLife.Objects.Person.GetHeldObject&lt;T&gt;()') should be animated with this person's movement animation.  
Note that this value is not saved to disk, and is reset to true every [Update(GameTime, TimeSpan, GameSpeed)](Person#TinyLife_Objects_Person_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Objects.Person.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') frame.  
```csharp
public bool AnimateHeldObject;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Objects_Person_AnimationSpeed'></a>
## Person.AnimationSpeed Field
The speed that this person's animation should run with.  
Note that this value is not saved to disk, and is reset to null every [Update(GameTime, TimeSpan, GameSpeed)](Person#TinyLife_Objects_Person_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Objects.Person.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') frame.  
```csharp
public float AnimationSpeed;
```
#### Field Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_Objects_Person_CurrentActions'></a>
## Person.CurrentActions Field
The actions that are currently being executed by this person.  
Use [EnqueueAction(ActionType, ActionInfo, bool, Nullable&lt;ActionVariety&gt;, bool, bool)](Person#TinyLife_Objects_Person_EnqueueAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo_bool_System_Nullable_TinyLife_Actions_ActionVariety__bool_bool) 'TinyLife.Objects.Person.EnqueueAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo, bool, System.Nullable&lt;TinyLife.Actions.ActionVariety&gt;, bool, bool)') and [CancelAction(Action, Action, bool)](Person#TinyLife_Objects_Person_CancelAction(TinyLife_Actions_Action_TinyLife_Actions_Action_bool) 'TinyLife.Objects.Person.CancelAction(TinyLife.Actions.Action, TinyLife.Actions.Action, bool)') to modify this list.  
```csharp
public readonly List<Action> CurrentActions;
```
#### Field Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[Action](Action 'TinyLife.Actions.Action')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='TinyLife_Objects_Person_CurrentPose'></a>
## Person.CurrentPose Field
This person's current [Pose](Person_Pose 'TinyLife.Objects.Person.Pose').  
Note that this value is reset to [Standing](Person_Pose#TinyLife_Objects_Person_Pose_Standing 'TinyLife.Objects.Person.Pose.Standing') every [Update(GameTime, TimeSpan, GameSpeed)](Person#TinyLife_Objects_Person_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Objects.Person.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') frame.  
```csharp
public Pose CurrentPose;
```
#### Field Value
[Pose](Person_Pose 'TinyLife.Objects.Person.Pose')
  
<a name='TinyLife_Objects_Person_EmotionModifiers'></a>
## Person.EmotionModifiers Field
The [Instance](EmotionModifier_Instance 'TinyLife.Emotions.EmotionModifier.Instance') objects that are currently applied to this person.  
To access this collection efficiently, use [AddEmotion(EmotionModifier, int, TimeSpan, bool)](Person#TinyLife_Objects_Person_AddEmotion(TinyLife_Emotions_EmotionModifier_int_System_TimeSpan_bool) 'TinyLife.Objects.Person.AddEmotion(TinyLife.Emotions.EmotionModifier, int, System.TimeSpan, bool)'), [RemoveEmotion(EmotionModifier)](Person#TinyLife_Objects_Person_RemoveEmotion(TinyLife_Emotions_EmotionModifier) 'TinyLife.Objects.Person.RemoveEmotion(TinyLife.Emotions.EmotionModifier)') and [LowerEmotion(EmotionType, float, GameSpeed)](Person#TinyLife_Objects_Person_LowerEmotion(TinyLife_Emotions_EmotionType_float_TinyLife_GameSpeed) 'TinyLife.Objects.Person.LowerEmotion(TinyLife.Emotions.EmotionType, float, TinyLife.GameSpeed)').  
```csharp
public readonly List<Instance> EmotionModifiers;
```
#### Field Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[Instance](EmotionModifier_Instance 'TinyLife.Emotions.EmotionModifier.Instance')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='TinyLife_Objects_Person_FirstName'></a>
## Person.FirstName Field
This person's first name  
```csharp
public string FirstName;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_Objects_Person_HeldObjectRotation'></a>
## Person.HeldObjectRotation Field
The rotation that the [GetHeldObject&lt;T&gt;()](Person#TinyLife_Objects_Person_GetHeldObject_T_() 'TinyLife.Objects.Person.GetHeldObject&lt;T&gt;()') should assume in this person's hand.  
If this value is set to null, the held object's rotation will be set to the person's [Rotation](Person#TinyLife_Objects_Person_Rotation 'TinyLife.Objects.Person.Rotation').  
Note that this value is not saved to disk, and is reset to null every [Update(GameTime, TimeSpan, GameSpeed)](Person#TinyLife_Objects_Person_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Objects.Person.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') frame.  
```csharp
public Nullable<Direction2> HeldObjectRotation;
```
#### Field Value
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')
  
<a name='TinyLife_Objects_Person_IsAromantic'></a>
## Person.IsAromantic Field
A field that stores whether this person is aromantic  
```csharp
public bool IsAromantic;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Objects_Person_IsAsexual'></a>
## Person.IsAsexual Field
A field that stores whether this person is asexual  
```csharp
public bool IsAsexual;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Objects_Person_LastBedSleptIn'></a>
## Person.LastBedSleptIn Field
The id of the last bed [Furniture](Furniture 'TinyLife.Objects.Furniture') that this person has slept in, or [System.Guid.Empty](https://docs.microsoft.com/en-us/dotnet/api/System.Guid.Empty 'System.Guid.Empty') if no such bed exists  
```csharp
public Guid LastBedSleptIn;
```
#### Field Value
[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')
  
<a name='TinyLife_Objects_Person_LastName'></a>
## Person.LastName Field
This person's last name  
```csharp
public string LastName;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_Objects_Person_LotEmployment'></a>
## Person.LotEmployment Field
The [Instance](LotEmployment_Instance 'TinyLife.World.LotEmployment.Instance') that this person works in.  
If this value is non-null, it implicitly means that this person does not have a [HomeLot](Person#TinyLife_Objects_Person_HomeLot 'TinyLife.Objects.Person.HomeLot') or [Household](Person#TinyLife_Objects_Person_Household 'TinyLife.Objects.Person.Household') that they are a part of.  
```csharp
public Instance LotEmployment;
```
#### Field Value
[Instance](LotEmployment_Instance 'TinyLife.World.LotEmployment.Instance')
  
<a name='TinyLife_Objects_Person_MaxRecentActionsAmount'></a>
## Person.MaxRecentActionsAmount Field
The maximum amount of recent actions that is stored in [RecentActions](Person#TinyLife_Objects_Person_RecentActions 'TinyLife.Objects.Person.RecentActions')
```csharp
public const int MaxRecentActionsAmount = 200;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='TinyLife_Objects_Person_Needs'></a>
## Person.Needs Field
This person's [Need](Need 'TinyLife.Need') data. When this person is instantiated, all of their needs are gathered from [Types](NeedType#TinyLife_NeedType_Types 'TinyLife.NeedType.Types') automatically.  
To access this collection efficiently, use [GetNeed(NeedType)](Person#TinyLife_Objects_Person_GetNeed(TinyLife_NeedType) 'TinyLife.Objects.Person.GetNeed(TinyLife.NeedType)') and [GetNeedPercentage(NeedType)](Person#TinyLife_Objects_Person_GetNeedPercentage(TinyLife_NeedType) 'TinyLife.Objects.Person.GetNeedPercentage(TinyLife.NeedType)').  
```csharp
public readonly Dictionary<string,Need> Needs;
```
#### Field Value
[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[Need](Need 'TinyLife.Need')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')
  
<a name='TinyLife_Objects_Person_Outfits'></a>
## Person.Outfits Field
A list of the outfits that this person has, gathered by the [CharacterCreator](CharacterCreator 'TinyLife.Uis.CharacterCreator').  
Each outfit is a dictionary that matches a [WornClothes](WornClothes 'TinyLife.Objects.WornClothes') item to its layer.  
```csharp
public readonly List<Dictionary<ClothesLayer,WornClothes>> Outfits;
```
#### Field Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[ClothesLayer](ClothesLayer 'TinyLife.Objects.ClothesLayer')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[WornClothes](WornClothes 'TinyLife.Objects.WornClothes')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='TinyLife_Objects_Person_PersonalityTypes'></a>
## Person.PersonalityTypes Field
The names of the [PersonalityType](PersonalityType 'TinyLife.PersonalityType') values that this person has.  
To access this collection efficiently, use [HasPersonality(PersonalityType)](Person#TinyLife_Objects_Person_HasPersonality(TinyLife_PersonalityType) 'TinyLife.Objects.Person.HasPersonality(TinyLife.PersonalityType)').  
```csharp
public readonly HashSet<string> PersonalityTypes;
```
#### Field Value
[System.Collections.Generic.HashSet&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')
  
<a name='TinyLife_Objects_Person_Portrait'></a>
## Person.Portrait Field
The [Microsoft.Xna.Framework.Graphics.RenderTarget2D](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.RenderTarget2D 'Microsoft.Xna.Framework.Graphics.RenderTarget2D') that this person's portrait is rendered onto.  
This will automatically be updated and can be used for rendering of any kind.  
```csharp
public readonly RenderTarget2D Portrait;
```
#### Field Value
[Microsoft.Xna.Framework.Graphics.RenderTarget2D](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.RenderTarget2D 'Microsoft.Xna.Framework.Graphics.RenderTarget2D')
  
<a name='TinyLife_Objects_Person_Projects'></a>
## Person.Projects Field
The [Project](Project 'TinyLife.Goals.Project') instances that this person currently has.  
Use [StartProject(Project)](Person#TinyLife_Objects_Person_StartProject(TinyLife_Goals_Project) 'TinyLife.Objects.Person.StartProject(TinyLife.Goals.Project)'), [GetProject(string, string)](Person#TinyLife_Objects_Person_GetProject(string_string) 'TinyLife.Objects.Person.GetProject(string, string)'), [GetProjects(string)](Person#TinyLife_Objects_Person_GetProjects(string) 'TinyLife.Objects.Person.GetProjects(string)') and [Remove()](Project#TinyLife_Goals_Project_Remove() 'TinyLife.Goals.Project.Remove()') to modify this collection effectively.  
```csharp
public readonly List<Project> Projects;
```
#### Field Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[Project](Project 'TinyLife.Goals.Project')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='TinyLife_Objects_Person_RecentActions'></a>
## Person.RecentActions Field
The [ActionType](ActionType 'TinyLife.Actions.ActionType') of actions that this person has done recently, in order that they have been done in, with the most recent action being at the end of the list.  
Note that the size of this list never exceeds [MaxRecentActionsAmount](Person#TinyLife_Objects_Person_MaxRecentActionsAmount 'TinyLife.Objects.Person.MaxRecentActionsAmount').  
Completed actions are added to this queue automatically.  
```csharp
public readonly List<ActionType> RecentActions;
```
#### Field Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[ActionType](ActionType 'TinyLife.Actions.ActionType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='TinyLife_Objects_Person_Relationships'></a>
## Person.Relationships Field
This person's [Relationship](Relationship 'TinyLife.Relationship') data.  
To access this collection efficiently, use [GetRelationship(Person, bool)](Person#TinyLife_Objects_Person_GetRelationship(TinyLife_Objects_Person_bool) 'TinyLife.Objects.Person.GetRelationship(TinyLife.Objects.Person, bool)') and [ChangeFriendship(Person, float)](Person#TinyLife_Objects_Person_ChangeFriendship(TinyLife_Objects_Person_float) 'TinyLife.Objects.Person.ChangeFriendship(TinyLife.Objects.Person, float)').  
```csharp
public readonly List<Relationship> Relationships;
```
#### Field Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[Relationship](Relationship 'TinyLife.Relationship')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='TinyLife_Objects_Person_Skills'></a>
## Person.Skills Field
This person's [Skill](Skill 'TinyLife.Skills.Skill') data.  
To access this collection efficiently, use [GetSkillLevel(SkillType)](Person#TinyLife_Objects_Person_GetSkillLevel(TinyLife_Skills_SkillType) 'TinyLife.Objects.Person.GetSkillLevel(TinyLife.Skills.SkillType)') and [GainSkill(SkillType, float, GameSpeed)](Person#TinyLife_Objects_Person_GainSkill(TinyLife_Skills_SkillType_float_TinyLife_GameSpeed) 'TinyLife.Objects.Person.GainSkill(TinyLife.Skills.SkillType, float, TinyLife.GameSpeed)').  
```csharp
public readonly Dictionary<string,Skill> Skills;
```
#### Field Value
[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[Skill](Skill 'TinyLife.Skills.Skill')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')
  
<a name='TinyLife_Objects_Person_Tint'></a>
## Person.Tint Field
A color that this person should render with.  
Note that this value is not saved to disk, and is reset to null every [Update(GameTime, TimeSpan, GameSpeed)](Person#TinyLife_Objects_Person_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Objects.Person.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') frame.  
```csharp
public Nullable<Color> Tint;
```
#### Field Value
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')
  
<a name='TinyLife_Objects_Person_VoicePitch'></a>
## Person.VoicePitch Field
The pitch of this person's voice, used for speaking ([Speak(SpeakStyle, float, float)](Person#TinyLife_Objects_Person_Speak(TinyLife_Objects_SpeakStyle_float_float) 'TinyLife.Objects.Person.Speak(TinyLife.Objects.SpeakStyle, float, float)')).  
The voice pitch should be between -1 and 1, but the character creator only sets it between -0.5 and 0.5.  
```csharp
public float VoicePitch;
```
#### Field Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_Objects_Person_WornLayers'></a>
## Person.WornLayers Field
The [ClothesLayer](ClothesLayer 'TinyLife.Objects.ClothesLayer') flags that represent what layers this person is currently wearing.  
Note that this value is reset to ~0 (every layer) every [Update(GameTime, TimeSpan, GameSpeed)](Person#TinyLife_Objects_Person_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Objects.Person.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') frame.  
```csharp
public ClothesLayer WornLayers;
```
#### Field Value
[ClothesLayer](ClothesLayer 'TinyLife.Objects.ClothesLayer')
  
### Properties
<a name='TinyLife_Objects_Person_AllActions'></a>
## Person.AllActions Property
A concatenation of [CurrentActions](Person#TinyLife_Objects_Person_CurrentActions 'TinyLife.Objects.Person.CurrentActions') and [ActionQueue](Person#TinyLife_Objects_Person_ActionQueue 'TinyLife.Objects.Person.ActionQueue') that represents all actions that the current person has knowledge about  
```csharp
public System.Collections.Generic.IEnumerable<TinyLife.Actions.Action> AllActions { get; }
```
#### Property Value
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Action](Action 'TinyLife.Actions.Action')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')
  
<a name='TinyLife_Objects_Person_CurrentEmote'></a>
## Person.CurrentEmote Property
The [Emote](Emote 'TinyLife.Actions.Emote') that this person is currently displaying.  
Use [DisplayEmote(EmoteCategory, float, float)](Person#TinyLife_Objects_Person_DisplayEmote(TinyLife_Actions_EmoteCategory_float_float) 'TinyLife.Objects.Person.DisplayEmote(TinyLife.Actions.EmoteCategory, float, float)') to modify this property.  
```csharp
public TinyLife.Actions.Emote CurrentEmote { get; set; }
```
#### Property Value
[Emote](Emote 'TinyLife.Actions.Emote')
  
<a name='TinyLife_Objects_Person_CurrentOutfit'></a>
## Person.CurrentOutfit Property
Returns the outfit that this person is currently wearing, which is the [Outfits](Person#TinyLife_Objects_Person_Outfits 'TinyLife.Objects.Person.Outfits') entry at the [CurrentOutfitIndex](Person#TinyLife_Objects_Person_CurrentOutfitIndex 'TinyLife.Objects.Person.CurrentOutfitIndex').  
```csharp
public System.Collections.Generic.Dictionary<TinyLife.Objects.ClothesLayer,TinyLife.Objects.WornClothes> CurrentOutfit { get; }
```
#### Property Value
[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[ClothesLayer](ClothesLayer 'TinyLife.Objects.ClothesLayer')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[WornClothes](WornClothes 'TinyLife.Objects.WornClothes')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')
  
<a name='TinyLife_Objects_Person_CurrentOutfitIndex'></a>
## Person.CurrentOutfitIndex Property
The index of the outfit, in the [Outfits](Person#TinyLife_Objects_Person_Outfits 'TinyLife.Objects.Person.Outfits') list, that this person is currently wearing.  
To change this value, use [SetCurrentOutfit(ClothesIntention, float)](Person#TinyLife_Objects_Person_SetCurrentOutfit(TinyLife_Objects_ClothesIntention_float) 'TinyLife.Objects.Person.SetCurrentOutfit(TinyLife.Objects.ClothesIntention, float)') or [SetCurrentOutfit(int)](Person#TinyLife_Objects_Person_SetCurrentOutfit(int) 'TinyLife.Objects.Person.SetCurrentOutfit(int)').  
```csharp
public int CurrentOutfitIndex { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='TinyLife_Objects_Person_CurrentRoom'></a>
## Person.CurrentRoom Property
The [Room](Room 'TinyLife.World.Room') that this person is currently in  
```csharp
public TinyLife.World.Room CurrentRoom { get; set; }
```
#### Property Value
[Room](Room 'TinyLife.World.Room')
  
<a name='TinyLife_Objects_Person_CurrentRoomDecorativeRating'></a>
## Person.CurrentRoomDecorativeRating Property
The decorative rating of the [CurrentRoom](Person#TinyLife_Objects_Person_CurrentRoom 'TinyLife.Objects.Person.CurrentRoom'), resulting from the [DecorativeRating](FurnitureType_TypeSettings#TinyLife_Objects_FurnitureType_TypeSettings_DecorativeRating 'TinyLife.Objects.FurnitureType.TypeSettings.DecorativeRating') of the contained furniture  
```csharp
public int CurrentRoomDecorativeRating { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='TinyLife_Objects_Person_CurrentSpeakStyle'></a>
## Person.CurrentSpeakStyle Property
The current speak styles that speaking sounds are chosen from.  
Use [Speak(SpeakStyle, float, float)](Person#TinyLife_Objects_Person_Speak(TinyLife_Objects_SpeakStyle_float_float) 'TinyLife.Objects.Person.Speak(TinyLife.Objects.SpeakStyle, float, float)') to modify this property.  
```csharp
public System.Nullable<TinyLife.Objects.SpeakStyle> CurrentSpeakStyle { get; set; }
```
#### Property Value
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[SpeakStyle](SpeakStyle 'TinyLife.Objects.SpeakStyle')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')
  
<a name='TinyLife_Objects_Person_DrawSize'></a>
## Person.DrawSize Property
The size, in draw space pixels, that this person's texture takes up.  
This is gathered from the [Body](ClothesLayer#TinyLife_Objects_ClothesLayer_Body 'TinyLife.Objects.ClothesLayer.Body') layer of its texture data.  
```csharp
public Microsoft.Xna.Framework.Point DrawSize { get; }
```
#### Property Value
[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')
  
<a name='TinyLife_Objects_Person_Emotion'></a>
## Person.Emotion Property
The [EmotionType](EmotionType 'TinyLife.Emotions.EmotionType') that this person currently has, resulting from their current [EmotionModifiers](Person#TinyLife_Objects_Person_EmotionModifiers 'TinyLife.Objects.Person.EmotionModifiers')
```csharp
public TinyLife.Emotions.EmotionType Emotion { get; }
```
#### Property Value
[EmotionType](EmotionType 'TinyLife.Emotions.EmotionType')
  
<a name='TinyLife_Objects_Person_FullName'></a>
## Person.FullName Property
This person's full name, which is a concatenation of their [FirstName](Person#TinyLife_Objects_Person_FirstName 'TinyLife.Objects.Person.FirstName') and [LastName](Person#TinyLife_Objects_Person_LastName 'TinyLife.Objects.Person.LastName').  
```csharp
public string FullName { get; }
```
#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_Objects_Person_HomeLot'></a>
## Person.HomeLot Property
The [Lot](Household#TinyLife_World_Household_Lot 'TinyLife.World.Household.Lot') that this household lives on.  
For exported households, this might be null.  
```csharp
public TinyLife.World.Lot HomeLot { get; }
```
#### Property Value
[Lot](Lot 'TinyLife.World.Lot')
  
<a name='TinyLife_Objects_Person_Household'></a>
## Person.Household Property
The [Household](Person#TinyLife_Objects_Person_Household 'TinyLife.Objects.Person.Household') that this person is a part of  
```csharp
public TinyLife.World.Household Household { get; }
```
#### Property Value
[Household](Household 'TinyLife.World.Household')
  
<a name='TinyLife_Objects_Person_IsCurrentHousehold'></a>
## Person.IsCurrentHousehold Property
A property that indicates whether or not this household is the same as [CurrentHousehold](GameImpl#TinyLife_GameImpl_CurrentHousehold 'TinyLife.GameImpl.CurrentHousehold')
```csharp
public bool IsCurrentHousehold { get; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Objects_Person_IsMoving'></a>
## Person.IsMoving Property
This property stores whether this person is currently moving.  
A person is considered moving when their [Position](MapObject#TinyLife_Objects_MapObject_Position 'TinyLife.Objects.MapObject.Position') has changed since the last update frame.  
```csharp
public bool IsMoving { get; set; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Objects_Person_Job'></a>
## Person.Job Property
The [Job](Person#TinyLife_Objects_Person_Job 'TinyLife.Objects.Person.Job') that this person currently has.  
To edit this value, use [SetJob(JobType)](Person#TinyLife_Objects_Person_SetJob(TinyLife_Goals_JobType) 'TinyLife.Objects.Person.SetJob(TinyLife.Goals.JobType)').  
```csharp
public TinyLife.Goals.Job Job { get; set; }
```
#### Property Value
[Job](Job 'TinyLife.Goals.Job')
  
<a name='TinyLife_Objects_Person_LastVisitedLot'></a>
## Person.LastVisitedLot Property
The [Lot](Lot 'TinyLife.World.Lot') that was last visited by this person.  
A visited lot is a lot that was actively moved to using [TinyLife.Actions.VisitLotAction](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.VisitLotAction 'TinyLife.Actions.VisitLotAction'), [TinyLife.Actions.GoHomeAction](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.GoHomeAction 'TinyLife.Actions.GoHomeAction') or if the person is currently occupying this lot.  
To modify this value, use [VisitLot(Lot)](Person#TinyLife_Objects_Person_VisitLot(TinyLife_World_Lot) 'TinyLife.Objects.Person.VisitLot(TinyLife.World.Lot)').  
```csharp
public TinyLife.World.Lot LastVisitedLot { get; }
```
#### Property Value
[Lot](Lot 'TinyLife.World.Lot')
  
<a name='TinyLife_Objects_Person_LotVisitCooldown'></a>
## Person.LotVisitCooldown Property
The amount of time that has to pass before this person can visit another lot.  
If [LastVisitedLot](Person#TinyLife_Objects_Person_LastVisitedLot 'TinyLife.Objects.Person.LastVisitedLot') is set using [VisitLot(Lot)](Person#TinyLife_Objects_Person_VisitLot(TinyLife_World_Lot) 'TinyLife.Objects.Person.VisitLot(TinyLife.World.Lot)'), this value will be set to 2 hours or 4 hours of in-game time, based on whether the visited lot is their home lot or not.  
```csharp
public System.TimeSpan LotVisitCooldown { get; set; }
```
#### Property Value
[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')
  
<a name='TinyLife_Objects_Person_Money'></a>
## Person.Money Property
The money that this household has, rounded by two digits after the decimal point  
```csharp
public float Money { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_Objects_Person_OccupiedActionSpot'></a>
## Person.OccupiedActionSpot Property
The [ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot') of the [OccupiedFurniture](Person#TinyLife_Objects_Person_OccupiedFurniture 'TinyLife.Objects.Person.OccupiedFurniture') that this person is currently occupying.  
Note that this value is not saved to disk, and is reset to null every [Update(GameTime, TimeSpan, GameSpeed)](Person#TinyLife_Objects_Person_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Objects.Person.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') frame.  
To edit this value, use [OccupyActionSpot(Furniture, ActionSpot, bool, Nullable&lt;Direction2&gt;)](Person#TinyLife_Objects_Person_OccupyActionSpot(TinyLife_Objects_Furniture_TinyLife_Objects_ActionSpot_bool_System_Nullable_MLEM_Misc_Direction2_) 'TinyLife.Objects.Person.OccupyActionSpot(TinyLife.Objects.Furniture, TinyLife.Objects.ActionSpot, bool, System.Nullable&lt;MLEM.Misc.Direction2&gt;)').  
```csharp
public TinyLife.Objects.ActionSpot OccupiedActionSpot { get; set; }
```
#### Property Value
[ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot')
  
<a name='TinyLife_Objects_Person_OccupiedFurniture'></a>
## Person.OccupiedFurniture Property
The [Furniture](Furniture 'TinyLife.Objects.Furniture') that this person is currently occupying.  
Note that this value is not saved to disk, and is reset to null every [Update(GameTime, TimeSpan, GameSpeed)](Person#TinyLife_Objects_Person_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Objects.Person.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') frame.  
To edit this value, use [OccupyActionSpot(Furniture, ActionSpot, bool, Nullable&lt;Direction2&gt;)](Person#TinyLife_Objects_Person_OccupyActionSpot(TinyLife_Objects_Furniture_TinyLife_Objects_ActionSpot_bool_System_Nullable_MLEM_Misc_Direction2_) 'TinyLife.Objects.Person.OccupyActionSpot(TinyLife.Objects.Furniture, TinyLife.Objects.ActionSpot, bool, System.Nullable&lt;MLEM.Misc.Direction2&gt;)').  
```csharp
public TinyLife.Objects.Furniture OccupiedFurniture { get; set; }
```
#### Property Value
[Furniture](Furniture 'TinyLife.Objects.Furniture')
  
<a name='TinyLife_Objects_Person_Rotation'></a>
## Person.Rotation Property
The [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2') that this person is currently facing in  
```csharp
public MLEM.Misc.Direction2 Rotation { get; set; }
```
#### Property Value
[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')
  
<a name='TinyLife_Objects_Person_VisualPosition'></a>
## Person.VisualPosition Property
The visual position of this person, which is influenced by their [Position](MapObject#TinyLife_Objects_MapObject_Position 'TinyLife.Objects.MapObject.Position') and a visual override that can be set using [OccupyActionSpot(Furniture, ActionSpot, bool, Nullable&lt;Direction2&gt;)](Person#TinyLife_Objects_Person_OccupyActionSpot(TinyLife_Objects_Furniture_TinyLife_Objects_ActionSpot_bool_System_Nullable_MLEM_Misc_Direction2_) 'TinyLife.Objects.Person.OccupyActionSpot(TinyLife.Objects.Furniture, TinyLife.Objects.ActionSpot, bool, System.Nullable&lt;MLEM.Misc.Direction2&gt;)').  
Note that, if changed using [OccupyActionSpot(Furniture, ActionSpot, bool, Nullable&lt;Direction2&gt;)](Person#TinyLife_Objects_Person_OccupyActionSpot(TinyLife_Objects_Furniture_TinyLife_Objects_ActionSpot_bool_System_Nullable_MLEM_Misc_Direction2_) 'TinyLife.Objects.Person.OccupyActionSpot(TinyLife.Objects.Furniture, TinyLife.Objects.ActionSpot, bool, System.Nullable&lt;MLEM.Misc.Direction2&gt;)'), this value is reset to [Position](MapObject#TinyLife_Objects_MapObject_Position 'TinyLife.Objects.MapObject.Position') every [Update(GameTime, TimeSpan, GameSpeed)](Person#TinyLife_Objects_Person_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Objects.Person.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') frame.  
Also note that the visual position does not affect collision detection or most interactions.  
```csharp
public Microsoft.Xna.Framework.Vector2 VisualPosition { get; }
```
#### Property Value
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')
  
<a name='TinyLife_Objects_Person_WornClothes'></a>
## Person.WornClothes Property
This dictionary is obsolete. Use [CurrentOutfit](Person#TinyLife_Objects_Person_CurrentOutfit 'TinyLife.Objects.Person.CurrentOutfit') instead.  
```csharp
public System.Collections.Generic.Dictionary<TinyLife.Objects.ClothesLayer,TinyLife.Objects.WornClothes> WornClothes { get; set; }
```
#### Property Value
[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[ClothesLayer](ClothesLayer 'TinyLife.Objects.ClothesLayer')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[WornClothes](WornClothes 'TinyLife.Objects.WornClothes')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')
  
### Methods
<a name='TinyLife_Objects_Person_~Person()'></a>
## Person.~Person() Method
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
```csharp
~Person();
```
  
<a name='TinyLife_Objects_Person_AddEmotion(TinyLife_Emotions_EmotionModifier_int_System_TimeSpan_bool)'></a>
## Person.AddEmotion(EmotionModifier, int, TimeSpan, bool) Method
Adds the given [EmotionModifier](EmotionModifier 'TinyLife.Emotions.EmotionModifier') with the given intensity and time  
```csharp
public bool AddEmotion(TinyLife.Emotions.EmotionModifier type, int amount, System.TimeSpan time, bool increaseExisting=false);
```
#### Parameters
<a name='TinyLife_Objects_Person_AddEmotion(TinyLife_Emotions_EmotionModifier_int_System_TimeSpan_bool)_type'></a>
`type` [EmotionModifier](EmotionModifier 'TinyLife.Emotions.EmotionModifier')  
The type of emotion to add
  
<a name='TinyLife_Objects_Person_AddEmotion(TinyLife_Emotions_EmotionModifier_int_System_TimeSpan_bool)_amount'></a>
`amount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The intensity of the emotion to add
  
<a name='TinyLife_Objects_Person_AddEmotion(TinyLife_Emotions_EmotionModifier_int_System_TimeSpan_bool)_time'></a>
`time` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of in-game time the emotion should last for
  
<a name='TinyLife_Objects_Person_AddEmotion(TinyLife_Emotions_EmotionModifier_int_System_TimeSpan_bool)_increaseExisting'></a>
`increaseExisting` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether existing emotion modifiers of the same type should be increased by the given time and amount. If this is false, existing emotions get removed instead.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the emotion could be added or it was already applied. If [increaseExisting](Person#TinyLife_Objects_Person_AddEmotion(TinyLife_Emotions_EmotionModifier_int_System_TimeSpan_bool)_increaseExisting 'TinyLife.Objects.Person.AddEmotion(TinyLife.Emotions.EmotionModifier, int, System.TimeSpan, bool).increaseExisting') is true, this method always returns true.
  
<a name='TinyLife_Objects_Person_CancelAction(TinyLife_Actions_Action_TinyLife_Actions_Action_bool)'></a>
## Person.CancelAction(Action, Action, bool) Method
Tries to cancel the given action, removing it from [CurrentActions](Person#TinyLife_Objects_Person_CurrentActions 'TinyLife.Objects.Person.CurrentActions') or [ActionQueue](Person#TinyLife_Objects_Person_ActionQueue 'TinyLife.Objects.Person.ActionQueue') in the process.  
If the action in question cannot be canceled, this method returns false.  
```csharp
public bool CancelAction(TinyLife.Actions.Action action, TinyLife.Actions.Action cancelSource=null, bool force=false);
```
#### Parameters
<a name='TinyLife_Objects_Person_CancelAction(TinyLife_Actions_Action_TinyLife_Actions_Action_bool)_action'></a>
`action` [Action](Action 'TinyLife.Actions.Action')  
The action to cancel
  
<a name='TinyLife_Objects_Person_CancelAction(TinyLife_Actions_Action_TinyLife_Actions_Action_bool)_cancelSource'></a>
`cancelSource` [Action](Action 'TinyLife.Actions.Action')  
The action that is responsible for this cancelation, or null by default
  
<a name='TinyLife_Objects_Person_CancelAction(TinyLife_Actions_Action_TinyLife_Actions_Action_bool)_force'></a>
`force` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether to cancel the action even if [CanCancel(Action)](Action#TinyLife_Actions_Action_CanCancel(TinyLife_Actions_Action) 'TinyLife.Actions.Action.CanCancel(TinyLife.Actions.Action)') returns false
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the action could be canceled successfully
  
<a name='TinyLife_Objects_Person_ChangeFriendship(TinyLife_Objects_Person_float)'></a>
## Person.ChangeFriendship(Person, float) Method
Changes the [FriendLevel](Relationship#TinyLife_Relationship_FriendLevel 'TinyLife.Relationship.FriendLevel')[Relationship](Relationship 'TinyLife.Relationship') wit the given person by the given amount.  
Additionally, a friendship [Particle](Particle 'TinyLife.Objects.Particle') is displayed and a [Notifications](Notifications 'TinyLife.Uis.Notifications') is displayed if the friendship type changes.  
```csharp
public void ChangeFriendship(TinyLife.Objects.Person person, float amount);
```
#### Parameters
<a name='TinyLife_Objects_Person_ChangeFriendship(TinyLife_Objects_Person_float)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person to change friendship with
  
<a name='TinyLife_Objects_Person_ChangeFriendship(TinyLife_Objects_Person_float)_amount'></a>
`amount` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The amount to change friendship by, can be negative
  
  
<a name='TinyLife_Objects_Person_ChangeRomance(TinyLife_Objects_Person_float)'></a>
## Person.ChangeRomance(Person, float) Method
Changes the [RomanceLevel](Relationship#TinyLife_Relationship_RomanceLevel 'TinyLife.Relationship.RomanceLevel')[Relationship](Relationship 'TinyLife.Relationship') wit the given person by the given amount.  
Additionally, a romance [Particle](Particle 'TinyLife.Objects.Particle') is displayed.  
```csharp
public void ChangeRomance(TinyLife.Objects.Person person, float amount);
```
#### Parameters
<a name='TinyLife_Objects_Person_ChangeRomance(TinyLife_Objects_Person_float)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person to change romance with
  
<a name='TinyLife_Objects_Person_ChangeRomance(TinyLife_Objects_Person_float)_amount'></a>
`amount` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The amount to change romance by, can be negative
  
  
<a name='TinyLife_Objects_Person_DepleteNeed(TinyLife_NeedType_float_TinyLife_GameSpeed)'></a>
## Person.DepleteNeed(NeedType, float, GameSpeed) Method
Depletes this person's [Need](Need 'TinyLife.Need') with the given [NeedType](NeedType 'TinyLife.NeedType') by the given amount  
Note that, when the "NoNeed" cheat is active, this method does nothing.  
```csharp
public void DepleteNeed(TinyLife.NeedType type, float amount, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife_Objects_Person_DepleteNeed(TinyLife_NeedType_float_TinyLife_GameSpeed)_type'></a>
`type` [NeedType](NeedType 'TinyLife.NeedType')  
The type of need to deplete
  
<a name='TinyLife_Objects_Person_DepleteNeed(TinyLife_NeedType_float_TinyLife_GameSpeed)_amount'></a>
`amount` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The amount to deplete the need by
  
<a name='TinyLife_Objects_Person_DepleteNeed(TinyLife_NeedType_float_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The speed that the need depletion should be influenced by
  
  
<a name='TinyLife_Objects_Person_Die(TinyLife_Objects_Person_DeathReason_bool)'></a>
## Person.Die(DeathReason, bool) Method
Causes this person to die, removing it from the world and optionally spawning a [TinyLife.Objects.FurnitureType.Gravestone](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.Gravestone 'TinyLife.Objects.FurnitureType.Gravestone').  
Note thta this method's content is executed at the end of the current [Update(GameTime, TimeSpan, GameSpeed)](Person#TinyLife_Objects_Person_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Objects.Person.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') frame, and not right away.  
```csharp
public void Die(TinyLife.Objects.Person.DeathReason reason, bool createGravestone=true);
```
#### Parameters
<a name='TinyLife_Objects_Person_Die(TinyLife_Objects_Person_DeathReason_bool)_reason'></a>
`reason` [DeathReason](Person_DeathReason 'TinyLife.Objects.Person.DeathReason')  
The reason for this person's death
  
<a name='TinyLife_Objects_Person_Die(TinyLife_Objects_Person_DeathReason_bool)_createGravestone'></a>
`createGravestone` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not to create a gravestone
  
  
<a name='TinyLife_Objects_Person_DisplayEmote(TinyLife_Actions_EmoteCategory_float_float)'></a>
## Person.DisplayEmote(EmoteCategory, float, float) Method
Causes this person to display a [Emote](Emote 'TinyLife.Actions.Emote') over its head for 1 to 3 seconds  
```csharp
public void DisplayEmote(TinyLife.Actions.EmoteCategory possibleCategories, float minimumSeconds=1f, float maximumSeconds=3f);
```
#### Parameters
<a name='TinyLife_Objects_Person_DisplayEmote(TinyLife_Actions_EmoteCategory_float_float)_possibleCategories'></a>
`possibleCategories` [EmoteCategory](EmoteCategory 'TinyLife.Actions.EmoteCategory')  
A combined flag that represents the categories to pick emotes from
  
<a name='TinyLife_Objects_Person_DisplayEmote(TinyLife_Actions_EmoteCategory_float_float)_minimumSeconds'></a>
`minimumSeconds` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The minimum amount of real-time seconds that the emote should be displayed for, or 1 by default
  
<a name='TinyLife_Objects_Person_DisplayEmote(TinyLife_Actions_EmoteCategory_float_float)_maximumSeconds'></a>
`maximumSeconds` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The maximum amount of real-time seconds that the emote should be displayed for, or 3 by default
  
  
<a name='TinyLife_Objects_Person_DisplayEmoteAndSpeak(TinyLife_Actions_EmoteCategory_TinyLife_Objects_SpeakStyle_float_float)'></a>
## Person.DisplayEmoteAndSpeak(EmoteCategory, SpeakStyle, float, float) Method
This is a combined helper method that invokes [DisplayEmote(EmoteCategory, float, float)](Person#TinyLife_Objects_Person_DisplayEmote(TinyLife_Actions_EmoteCategory_float_float) 'TinyLife.Objects.Person.DisplayEmote(TinyLife.Actions.EmoteCategory, float, float)') and [Speak(SpeakStyle, float, float)](Person#TinyLife_Objects_Person_Speak(TinyLife_Objects_SpeakStyle_float_float) 'TinyLife.Objects.Person.Speak(TinyLife.Objects.SpeakStyle, float, float)') together.  
Since both methods choose a random amount of time for their actions independently, the emote display might end at a different time than the speaking sound.  
```csharp
public void DisplayEmoteAndSpeak(TinyLife.Actions.EmoteCategory emoteCategories, TinyLife.Objects.SpeakStyle speakStyles, float minimumSeconds=1f, float maximumSeconds=3f);
```
#### Parameters
<a name='TinyLife_Objects_Person_DisplayEmoteAndSpeak(TinyLife_Actions_EmoteCategory_TinyLife_Objects_SpeakStyle_float_float)_emoteCategories'></a>
`emoteCategories` [EmoteCategory](EmoteCategory 'TinyLife.Actions.EmoteCategory')  
The emote categories to choose from, can be a combined flag
  
<a name='TinyLife_Objects_Person_DisplayEmoteAndSpeak(TinyLife_Actions_EmoteCategory_TinyLife_Objects_SpeakStyle_float_float)_speakStyles'></a>
`speakStyles` [SpeakStyle](SpeakStyle 'TinyLife.Objects.SpeakStyle')  
The speak styles to choose from, can be a combined flag
  
<a name='TinyLife_Objects_Person_DisplayEmoteAndSpeak(TinyLife_Actions_EmoteCategory_TinyLife_Objects_SpeakStyle_float_float)_minimumSeconds'></a>
`minimumSeconds` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The minimum amount of time, in seconds, to speak and display the emote for
  
<a name='TinyLife_Objects_Person_DisplayEmoteAndSpeak(TinyLife_Actions_EmoteCategory_TinyLife_Objects_SpeakStyle_float_float)_maximumSeconds'></a>
`maximumSeconds` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The maximum amount of time, in seconds, to speak and display the emote for
  
  
<a name='TinyLife_Objects_Person_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)'></a>
## Person.Draw(GameTime, SpriteBatch, Vector2, Nullable&lt;Color&gt;) Method
Draws this object on the current [Map](MapObject#TinyLife_Objects_MapObject_Map 'TinyLife.Objects.MapObject.Map'), at the current [Position](MapObject#TinyLife_Objects_MapObject_Position 'TinyLife.Objects.MapObject.Position').  
```csharp
public override void Draw(Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, Microsoft.Xna.Framework.Vector2 _, System.Nullable<Microsoft.Xna.Framework.Color> overrideColor);
```
#### Parameters
<a name='TinyLife_Objects_Person_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The current time
  
<a name='TinyLife_Objects_Person_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to use for drawing
  
<a name='TinyLife_Objects_Person_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)__'></a>
`_` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
  
<a name='TinyLife_Objects_Person_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)_overrideColor'></a>
`overrideColor` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The color that should be used instead of this object's actual color. If null, the object's regular color should be used.
  
  
<a name='TinyLife_Objects_Person_DrawUi(Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_float_MLEM_Misc_Direction2)'></a>
## Person.DrawUi(SpriteBatch, Vector2, float, Direction2) Method
Renders this person on a ui level rather than a world level  
```csharp
public void DrawUi(Microsoft.Xna.Framework.Graphics.SpriteBatch batch, Microsoft.Xna.Framework.Vector2 pos, float scale, MLEM.Misc.Direction2 rotation=MLEM.Misc.Direction2.Right);
```
#### Parameters
<a name='TinyLife_Objects_Person_DrawUi(Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_float_MLEM_Misc_Direction2)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to use for drawing
  
<a name='TinyLife_Objects_Person_DrawUi(Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_float_MLEM_Misc_Direction2)_pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position, in screen space, to draw at
  
<a name='TinyLife_Objects_Person_DrawUi(Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_float_MLEM_Misc_Direction2)_scale'></a>
`scale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The scale to draw with
  
<a name='TinyLife_Objects_Person_DrawUi(Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_float_MLEM_Misc_Direction2)_rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The rotation that this person should be drawn with. Defaults to [MLEM.Misc.Direction2.Right](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2.Right 'MLEM.Misc.Direction2.Right').
  
  
<a name='TinyLife_Objects_Person_EnqueueAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo_bool_System_Nullable_TinyLife_Actions_ActionVariety__bool_bool)'></a>
## Person.EnqueueAction(ActionType, ActionInfo, bool, Nullable&lt;ActionVariety&gt;, bool, bool) Method
Enqueues the given action into [ActionQueue](Person#TinyLife_Objects_Person_ActionQueue 'TinyLife.Objects.Person.ActionQueue') to be executed later.  
```csharp
public TinyLife.Actions.Action EnqueueAction(TinyLife.Actions.ActionType type, TinyLife.Actions.ActionInfo info, bool automatic, System.Nullable<TinyLife.Actions.ActionVariety> variety=null, bool priority=false, bool force=false);
```
#### Parameters
<a name='TinyLife_Objects_Person_EnqueueAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo_bool_System_Nullable_TinyLife_Actions_ActionVariety__bool_bool)_type'></a>
`type` [ActionType](ActionType 'TinyLife.Actions.ActionType')  
The type of action to enqueue
  
<a name='TinyLife_Objects_Person_EnqueueAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo_bool_System_Nullable_TinyLife_Actions_ActionVariety__bool_bool)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action information
  
<a name='TinyLife_Objects_Person_EnqueueAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo_bool_System_Nullable_TinyLife_Actions_ActionVariety__bool_bool)_automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action is considered to have started automatically (or invoked by a player)
  
<a name='TinyLife_Objects_Person_EnqueueAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo_bool_System_Nullable_TinyLife_Actions_ActionVariety__bool_bool)_variety'></a>
`variety` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[ActionVariety](ActionVariety 'TinyLife.Actions.ActionVariety')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The variety of the action to start, or null if this action has no varieties
  
<a name='TinyLife_Objects_Person_EnqueueAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo_bool_System_Nullable_TinyLife_Actions_ActionVariety__bool_bool)_priority'></a>
`priority` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether to add this action to the start of the action queue rather than the end
  
<a name='TinyLife_Objects_Person_EnqueueAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo_bool_System_Nullable_TinyLife_Actions_ActionVariety__bool_bool)_force'></a>
`force` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether to start the action even if [CanExecute](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_CanExecute 'TinyLife.Actions.ActionType.TypeSettings.CanExecute') returns false
  
#### Returns
[Action](Action 'TinyLife.Actions.Action')  
The created action, or null if the action cannot be executed
  
<a name='TinyLife_Objects_Person_FindPathAsync(Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Point_MLEM_Pathfinding_AStar_Microsoft_Xna_Framework_Point__GetCost_System_Nullable_bool_)'></a>
## Person.FindPathAsync(Point, Point, GetCost, Nullable&lt;bool&gt;) Method
Finds a path asynchronously using the A* pathfinding algorithm.  
Note that the found path is not automatically embarked on.  
Usually, this method should not be used, but [GoHereAction](GoHereAction 'TinyLife.Actions.GoHereAction') should be used instead.  
```csharp
public System.Threading.Tasks.Task<System.Collections.Generic.Stack<Microsoft.Xna.Framework.Point>> FindPathAsync(Microsoft.Xna.Framework.Point start, Microsoft.Xna.Framework.Point goal, MLEM.Pathfinding.AStar<Microsoft.Xna.Framework.Point>.GetCost costFunction=null, System.Nullable<bool> allowDiagonals=null);
```
#### Parameters
<a name='TinyLife_Objects_Person_FindPathAsync(Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Point_MLEM_Pathfinding_AStar_Microsoft_Xna_Framework_Point__GetCost_System_Nullable_bool_)_start'></a>
`start` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The start tile position
  
<a name='TinyLife_Objects_Person_FindPathAsync(Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Point_MLEM_Pathfinding_AStar_Microsoft_Xna_Framework_Point__GetCost_System_Nullable_bool_)_goal'></a>
`goal` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The goal tile position
  
<a name='TinyLife_Objects_Person_FindPathAsync(Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Point_MLEM_Pathfinding_AStar_Microsoft_Xna_Framework_Point__GetCost_System_Nullable_bool_)_costFunction'></a>
`costFunction` [MLEM.Pathfinding.AStar.GetCost&lt;](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Pathfinding.AStar-1.GetCost 'MLEM.Pathfinding.AStar`1.GetCost')[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Pathfinding.AStar-1.GetCost 'MLEM.Pathfinding.AStar`1.GetCost')  
The function to use for determining the cost of tiles
  
<a name='TinyLife_Objects_Person_FindPathAsync(Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Point_MLEM_Pathfinding_AStar_Microsoft_Xna_Framework_Point__GetCost_System_Nullable_bool_)_allowDiagonals'></a>
`allowDiagonals` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Whether diagonal movement should be allowed
  
#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[System.Collections.Generic.Stack&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Stack-1 'System.Collections.Generic.Stack`1')[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Stack-1 'System.Collections.Generic.Stack`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  
A task that, when completed, returns the path found or an empty stack if there is none
  
<a name='TinyLife_Objects_Person_FocusCameraOnEvent()'></a>
## Person.FocusCameraOnEvent() Method
A helper method that causes the game camera to focus on this person if it is relevant.  
This person is considered relevant if its [Household](Person#TinyLife_Objects_Person_Household 'TinyLife.Objects.Person.Household') is current or if the [CurrentLot](MapObject#TinyLife_Objects_MapObject_CurrentLot 'TinyLife.Objects.MapObject.CurrentLot') is visible to the [CurrentHousehold](GameImpl#TinyLife_GameImpl_CurrentHousehold 'TinyLife.GameImpl.CurrentHousehold').  
```csharp
public void FocusCameraOnEvent();
```
  
<a name='TinyLife_Objects_Person_GainSkill(TinyLife_Skills_SkillType_float_TinyLife_GameSpeed)'></a>
## Person.GainSkill(SkillType, float, GameSpeed) Method
Causes this person to gain the skill with the given [SkillType](SkillType 'TinyLife.Skills.SkillType') and raises it by the given amount.  
Note that [PersonalityTypes](Person#TinyLife_Objects_Person_PersonalityTypes 'TinyLife.Objects.Person.PersonalityTypes') influence the skinn gain automatically.  
```csharp
public void GainSkill(TinyLife.Skills.SkillType type, float amount, TinyLife.GameSpeed speed=TinyLife.GameSpeed.Regular);
```
#### Parameters
<a name='TinyLife_Objects_Person_GainSkill(TinyLife_Skills_SkillType_float_TinyLife_GameSpeed)_type'></a>
`type` [SkillType](SkillType 'TinyLife.Skills.SkillType')  
The type of skill to gain
  
<a name='TinyLife_Objects_Person_GainSkill(TinyLife_Skills_SkillType_float_TinyLife_GameSpeed)_amount'></a>
`amount` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The amount of skill points to gain
  
<a name='TinyLife_Objects_Person_GainSkill(TinyLife_Skills_SkillType_float_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The speed with which the skill gain should be influenced
  
  
<a name='TinyLife_Objects_Person_GetCategories(TinyLife_Objects_Person)'></a>
## Person.GetCategories(Person) Method
Returns a set of [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory') flags that this object has, based on the given [Person](Person 'TinyLife.Objects.Person').  
```csharp
public override TinyLife.Objects.ObjectCategory GetCategories(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_Objects_Person_GetCategories(TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person to query categories for
  
#### Returns
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
A set of categories that this object has
  
<a name='TinyLife_Objects_Person_GetEfficiencyModifier(TinyLife_Skills_SkillType_float)'></a>
## Person.GetEfficiencyModifier(SkillType, float) Method
Returns a multiplier (which will be close to 1) of how "efficiently" this person currently works and moves.  
This value is influenced by the level of the passed [skill](Person#TinyLife_Objects_Person_GetEfficiencyModifier(TinyLife_Skills_SkillType_float)_skill 'TinyLife.Objects.Person.GetEfficiencyModifier(TinyLife.Skills.SkillType, float).skill') as well as this person's [Emotion](Person#TinyLife_Objects_Person_Emotion 'TinyLife.Objects.Person.Emotion') and [PersonalityTypes](Person#TinyLife_Objects_Person_PersonalityTypes 'TinyLife.Objects.Person.PersonalityTypes').  
```csharp
public float GetEfficiencyModifier(TinyLife.Skills.SkillType skill=null, float levelModifier=0.1f);
```
#### Parameters
<a name='TinyLife_Objects_Person_GetEfficiencyModifier(TinyLife_Skills_SkillType_float)_skill'></a>
`skill` [SkillType](SkillType 'TinyLife.Skills.SkillType')  
A skill that optionally influences the efficiency
  
<a name='TinyLife_Objects_Person_GetEfficiencyModifier(TinyLife_Skills_SkillType_float)_levelModifier'></a>
`levelModifier` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The amount that each [skill](Person#TinyLife_Objects_Person_GetEfficiencyModifier(TinyLife_Skills_SkillType_float)_skill 'TinyLife.Objects.Person.GetEfficiencyModifier(TinyLife.Skills.SkillType, float).skill') level should influence the efficiency by. Defaults to 0.1.
  
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The person's efficiency, which is a value close to or equal to 1
  
<a name='TinyLife_Objects_Person_GetFreeActionSpotInfo(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory)'></a>
## Person.GetFreeActionSpotInfo(Person, ObjectCategory) Method
Returns the first free action spot, packed into an [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo').  
```csharp
public override TinyLife.Actions.ActionInfo GetFreeActionSpotInfo(TinyLife.Objects.Person person, TinyLife.Objects.ObjectCategory context=null);
```
#### Parameters
<a name='TinyLife_Objects_Person_GetFreeActionSpotInfo(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person to query free action spots for
  
<a name='TinyLife_Objects_Person_GetFreeActionSpotInfo(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory)_context'></a>
`context` [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
The object category that this action spot needs to have
  
#### Returns
[ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The first free action spot as an [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')
  
<a name='TinyLife_Objects_Person_GetFreeTalkingSpots(TinyLife_Objects_Person)'></a>
## Person.GetFreeTalkingSpots(Person) Method
Returns a set of locations, in world space, that this person can be talked to from while standing in its current location  
```csharp
public System.Collections.Generic.IEnumerable<Microsoft.Xna.Framework.Vector2> GetFreeTalkingSpots(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_Objects_Person_GetFreeTalkingSpots(TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of free talking spots
  
<a name='TinyLife_Objects_Person_GetHeldActionInfo()'></a>
## Person.GetHeldActionInfo() Method
Returns a [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo') for the [GetHeldObject&lt;T&gt;()](Person#TinyLife_Objects_Person_GetHeldObject_T_() 'TinyLife.Objects.Person.GetHeldObject&lt;T&gt;()'), or null if there is none.  
```csharp
public TinyLife.Actions.ActionInfo GetHeldActionInfo();
```
#### Returns
[ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The held action info
  
<a name='TinyLife_Objects_Person_GetHeldObject_T_()'></a>
## Person.GetHeldObject&lt;T&gt;() Method
Returns the [Furniture](Furniture 'TinyLife.Objects.Furniture') that this person is currently holding in their hands.  
Note that, if the held object is not of the required type [T](Person#TinyLife_Objects_Person_GetHeldObject_T_()_T 'TinyLife.Objects.Person.GetHeldObject&lt;T&gt;().T'), null is returned.  
```csharp
public T GetHeldObject<T>()
    where T : TinyLife.Objects.Furniture;
```
#### Type parameters
<a name='TinyLife_Objects_Person_GetHeldObject_T_()_T'></a>
`T`  
The type that the held furniture is expected to have
  
#### Returns
[T](Person#TinyLife_Objects_Person_GetHeldObject_T_()_T 'TinyLife.Objects.Person.GetHeldObject&lt;T&gt;().T')  
The held furniture
  
<a name='TinyLife_Objects_Person_GetHomeLocation()'></a>
## Person.GetHomeLocation() Method
Shorthand method for [GetHomeLocation(Person)](Lot#TinyLife_World_Lot_GetHomeLocation(TinyLife_Objects_Person) 'TinyLife.World.Lot.GetHomeLocation(TinyLife.Objects.Person)') that returns the home location of this person's [Household](Person#TinyLife_Objects_Person_Household 'TinyLife.Objects.Person.Household')'s lot  
```csharp
public Microsoft.Xna.Framework.Vector2 GetHomeLocation();
```
#### Returns
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
This person's home location
  
<a name='TinyLife_Objects_Person_GetHoverInfo()'></a>
## Person.GetHoverInfo() Method
Returns a [MLEM.Ui.Elements.Tooltip](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Tooltip 'MLEM.Ui.Elements.Tooltip') object that is displayed whenever the mouse is hovered over this object in the world.  
By default, this method returns null, which will cause no tooltip to be displayed.  
```csharp
public override MLEM.Ui.Elements.Tooltip GetHoverInfo();
```
#### Returns
[MLEM.Ui.Elements.Tooltip](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Tooltip 'MLEM.Ui.Elements.Tooltip')  
The tooltip to display
  
<a name='TinyLife_Objects_Person_GetMatchingOutfit(TinyLife_Objects_ClothesIntention_float)'></a>
## Person.GetMatchingOutfit(ClothesIntention, float) Method
Returns the index of the [Outfits](Person#TinyLife_Objects_Person_Outfits 'TinyLife.Objects.Person.Outfits') collection that best matches the given [ClothesIntention](ClothesIntention 'TinyLife.Objects.ClothesIntention').  
This method internally uses [GetIntentionMatchingOutfit(IEnumerable&lt;IEnumerable&lt;Clothes&gt;&gt;, ClothesIntention, float)](Clothes#TinyLife_Objects_Clothes_GetIntentionMatchingOutfit(System_Collections_Generic_IEnumerable_System_Collections_Generic_IEnumerable_TinyLife_Objects_Clothes___TinyLife_Objects_ClothesIntention_float) 'TinyLife.Objects.Clothes.GetIntentionMatchingOutfit(System.Collections.Generic.IEnumerable&lt;System.Collections.Generic.IEnumerable&lt;TinyLife.Objects.Clothes&gt;&gt;, TinyLife.Objects.ClothesIntention, float)').  
```csharp
public int GetMatchingOutfit(TinyLife.Objects.ClothesIntention intention, float requiredMatchPercentage=0f);
```
#### Parameters
<a name='TinyLife_Objects_Person_GetMatchingOutfit(TinyLife_Objects_ClothesIntention_float)_intention'></a>
`intention` [ClothesIntention](ClothesIntention 'TinyLife.Objects.ClothesIntention')  
The intention to match the best outfit to
  
<a name='TinyLife_Objects_Person_GetMatchingOutfit(TinyLife_Objects_ClothesIntention_float)_requiredMatchPercentage'></a>
`requiredMatchPercentage` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
An optional minimum percentage that the returned outfit needs to have. If this is greater than 0, this method can return -1, meaning no outfit is sufficiently matching.
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The index in the [Outfits](Person#TinyLife_Objects_Person_Outfits 'TinyLife.Objects.Person.Outfits') collection that best matches the intention, or -1 if [requiredMatchPercentage](Person#TinyLife_Objects_Person_GetMatchingOutfit(TinyLife_Objects_ClothesIntention_float)_requiredMatchPercentage 'TinyLife.Objects.Person.GetMatchingOutfit(TinyLife.Objects.ClothesIntention, float).requiredMatchPercentage') is set and there is no sufficient match
  
<a name='TinyLife_Objects_Person_GetNeed(TinyLife_NeedType)'></a>
## Person.GetNeed(NeedType) Method
Returns the [Need](Need 'TinyLife.Need')[Value](Need#TinyLife_Need_Value 'TinyLife.Need.Value') of the given type for this person  
```csharp
public float GetNeed(TinyLife.NeedType type);
```
#### Parameters
<a name='TinyLife_Objects_Person_GetNeed(TinyLife_NeedType)_type'></a>
`type` [NeedType](NeedType 'TinyLife.NeedType')  
The type of need that should be returned
  
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
This person's need value
  
<a name='TinyLife_Objects_Person_GetNeedPercentage(TinyLife_NeedType)'></a>
## Person.GetNeedPercentage(NeedType) Method
Returns the [Need](Need 'TinyLife.Need')[Percentage](Need#TinyLife_Need_Percentage 'TinyLife.Need.Percentage') of the given type for this person  
```csharp
public float GetNeedPercentage(TinyLife.NeedType type);
```
#### Parameters
<a name='TinyLife_Objects_Person_GetNeedPercentage(TinyLife_NeedType)_type'></a>
`type` [NeedType](NeedType 'TinyLife.NeedType')  
The type of need that should be returned
  
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
This person's need percentage
  
<a name='TinyLife_Objects_Person_GetPassiveActionPriority(TinyLife_Actions_ActionType)'></a>
## Person.GetPassiveActionPriority(ActionType) Method
Returns the passive priority for the given [ActionType](ActionType 'TinyLife.Actions.ActionType').  
This method evaluates the action's own [PassivePriority](ActionType_AiSettings#TinyLife_Actions_ActionType_AiSettings_PassivePriority 'TinyLife.Actions.ActionType.AiSettings.PassivePriority') and adds additional factors like [TinyLife.PersonalityType.Extroverted](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.PersonalityType.Extroverted 'TinyLife.PersonalityType.Extroverted') and [TinyLife.PersonalityType.Introverted](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.PersonalityType.Introverted 'TinyLife.PersonalityType.Introverted') modifiers for social actions.  
You can use [OnGetPassiveActionPriority](Person#TinyLife_Objects_Person_OnGetPassiveActionPriority 'TinyLife.Objects.Person.OnGetPassiveActionPriority') to change the return value of this method.  
```csharp
public float GetPassiveActionPriority(TinyLife.Actions.ActionType type);
```
#### Parameters
<a name='TinyLife_Objects_Person_GetPassiveActionPriority(TinyLife_Actions_ActionType)_type'></a>
`type` [ActionType](ActionType 'TinyLife.Actions.ActionType')  
The type of action to get the passive priority for
  
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The action's passive priority
  
<a name='TinyLife_Objects_Person_GetProject(string_string)'></a>
## Person.GetProject(string, string) Method
Returns a project of the given [Type](Project#TinyLife_Goals_Project_Type 'TinyLife.Goals.Project.Type') with the given [Name](Project#TinyLife_Goals_Project_Name 'TinyLife.Goals.Project.Name').  
```csharp
public TinyLife.Goals.Project GetProject(string type, string name);
```
#### Parameters
<a name='TinyLife_Objects_Person_GetProject(string_string)_type'></a>
`type` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The [Type](Project#TinyLife_Goals_Project_Type 'TinyLife.Goals.Project.Type') of the project to return
  
<a name='TinyLife_Objects_Person_GetProject(string_string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The [Name](Project#TinyLife_Goals_Project_Name 'TinyLife.Goals.Project.Name') of the project to return
  
#### Returns
[Project](Project 'TinyLife.Goals.Project')  
The matching project, or null if there is none
  
<a name='TinyLife_Objects_Person_GetProjects(string)'></a>
## Person.GetProjects(string) Method
Returns all of the projects of the given [Type](Project#TinyLife_Goals_Project_Type 'TinyLife.Goals.Project.Type') that this person has.  
To access all projects regardless of type, iterate the [Projects](Person#TinyLife_Objects_Person_Projects 'TinyLife.Objects.Person.Projects') list instead.  
```csharp
public System.Collections.Generic.IEnumerable<TinyLife.Goals.Project> GetProjects(string type);
```
#### Parameters
<a name='TinyLife_Objects_Person_GetProjects(string)_type'></a>
`type` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The [Type](Project#TinyLife_Goals_Project_Type 'TinyLife.Goals.Project.Type') of project to return
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Project](Project 'TinyLife.Goals.Project')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of projects that match the given type
  
<a name='TinyLife_Objects_Person_GetRandomSpeakSound(TinyLife_Objects_SpeakStyle_System_Collections_Generic_List_Microsoft_Xna_Framework_Audio_SoundEffect__System_Nullable_System_TimeSpan_)'></a>
## Person.GetRandomSpeakSound(SpeakStyle, List&lt;SoundEffect&gt;, Nullable&lt;TimeSpan&gt;) Method
Returns a random sound effect which is a speak sound that matches any of the given [SpeakStyle](SpeakStyle 'TinyLife.Objects.SpeakStyle') flag values  
```csharp
public static Microsoft.Xna.Framework.Audio.SoundEffect GetRandomSpeakSound(TinyLife.Objects.SpeakStyle style, System.Collections.Generic.List<Microsoft.Xna.Framework.Audio.SoundEffect> avoid=null, System.Nullable<System.TimeSpan> maxLength=null);
```
#### Parameters
<a name='TinyLife_Objects_Person_GetRandomSpeakSound(TinyLife_Objects_SpeakStyle_System_Collections_Generic_List_Microsoft_Xna_Framework_Audio_SoundEffect__System_Nullable_System_TimeSpan_)_style'></a>
`style` [SpeakStyle](SpeakStyle 'TinyLife.Objects.SpeakStyle')  
The styles to chooose sounds from, can be a combined flag
  
<a name='TinyLife_Objects_Person_GetRandomSpeakSound(TinyLife_Objects_SpeakStyle_System_Collections_Generic_List_Microsoft_Xna_Framework_Audio_SoundEffect__System_Nullable_System_TimeSpan_)_avoid'></a>
`avoid` [System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[Microsoft.Xna.Framework.Audio.SoundEffect](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Audio.SoundEffect 'Microsoft.Xna.Framework.Audio.SoundEffect')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
A list of sounds that will not be chosen from, even if they match the passed styles
  
<a name='TinyLife_Objects_Person_GetRandomSpeakSound(TinyLife_Objects_SpeakStyle_System_Collections_Generic_List_Microsoft_Xna_Framework_Audio_SoundEffect__System_Nullable_System_TimeSpan_)_maxLength'></a>
`maxLength` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The maximum length for the returned sound effect to have, or null to return sounds of any length
  
#### Returns
[Microsoft.Xna.Framework.Audio.SoundEffect](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Audio.SoundEffect 'Microsoft.Xna.Framework.Audio.SoundEffect')  
A random sound effect that matches the given properties
  
<a name='TinyLife_Objects_Person_GetRelationship(TinyLife_Objects_Person_bool)'></a>
## Person.GetRelationship(Person, bool) Method
Returns the current relationship level for the given [Person](Person 'TinyLife.Objects.Person').  
Note that this returns this person's [Relationships](Person#TinyLife_Objects_Person_Relationships 'TinyLife.Objects.Person.Relationships') entry, which might have different values from the passed [Person](Person 'TinyLife.Objects.Person')'s.  
```csharp
public TinyLife.Relationship GetRelationship(TinyLife.Objects.Person person, bool initialize);
```
#### Parameters
<a name='TinyLife_Objects_Person_GetRelationship(TinyLife_Objects_Person_bool)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person to get relationship values for
  
<a name='TinyLife_Objects_Person_GetRelationship(TinyLife_Objects_Person_bool)_initialize'></a>
`initialize` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether a new relationship should be added to the relationships menu if no relationship exists yet
  
#### Returns
[Relationship](Relationship 'TinyLife.Relationship')  
The relationship, or null if there is none and [initialize](Person#TinyLife_Objects_Person_GetRelationship(TinyLife_Objects_Person_bool)_initialize 'TinyLife.Objects.Person.GetRelationship(TinyLife.Objects.Person, bool).initialize') is false
  
<a name='TinyLife_Objects_Person_GetRelationshipType(TinyLife_Objects_Person)'></a>
## Person.GetRelationshipType(Person) Method
Returns the [RelationshipType](RelationshipType 'TinyLife.RelationshipType') that this person has to the given [Person](Person 'TinyLife.Objects.Person').  
This is a helper method that returns the relationship type of [GetRelationship(Person, bool)](Person#TinyLife_Objects_Person_GetRelationship(TinyLife_Objects_Person_bool) 'TinyLife.Objects.Person.GetRelationship(TinyLife.Objects.Person, bool)'), or [Acquaintances](RelationshipType#TinyLife_RelationshipType_Acquaintances 'TinyLife.RelationshipType.Acquaintances') if there is no relationship.  
```csharp
public TinyLife.RelationshipType GetRelationshipType(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_Objects_Person_GetRelationshipType(TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
  
#### Returns
[RelationshipType](RelationshipType 'TinyLife.RelationshipType')  
  
<a name='TinyLife_Objects_Person_GetSkillLevel(TinyLife_Skills_SkillType)'></a>
## Person.GetSkillLevel(SkillType) Method
Returns the level of the [Skill](Skill 'TinyLife.Skills.Skill') of the given type that this person has.  
If this person does not have the given skill, 0 is returned.  
```csharp
public int GetSkillLevel(TinyLife.Skills.SkillType type);
```
#### Parameters
<a name='TinyLife_Objects_Person_GetSkillLevel(TinyLife_Skills_SkillType)_type'></a>
`type` [SkillType](SkillType 'TinyLife.Skills.SkillType')  
The type of skill to query
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The person's skill level
  
<a name='TinyLife_Objects_Person_GetSkillPercentage(TinyLife_Skills_SkillType)'></a>
## Person.GetSkillPercentage(SkillType) Method
Returns the total skill level percentage of the given skill for this person.  
This is a shorthand for [LevelPercentage](Skill#TinyLife_Skills_Skill_LevelPercentage 'TinyLife.Skills.Skill.LevelPercentage').  
```csharp
public float GetSkillPercentage(TinyLife.Skills.SkillType type);
```
#### Parameters
<a name='TinyLife_Objects_Person_GetSkillPercentage(TinyLife_Skills_SkillType)_type'></a>
`type` [SkillType](SkillType 'TinyLife.Skills.SkillType')  
The type of skill to query
  
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The person's skill level percentage
  
<a name='TinyLife_Objects_Person_GetWalkSpeed()'></a>
## Person.GetWalkSpeed() Method
Returns this person's current walk speed, per update frame.  
The walk speed is influenced by their [PersonalityTypes](Person#TinyLife_Objects_Person_PersonalityTypes 'TinyLife.Objects.Person.PersonalityTypes') and [Emotion](Person#TinyLife_Objects_Person_Emotion 'TinyLife.Objects.Person.Emotion').  
```csharp
public float GetWalkSpeed();
```
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The walk speed
  
<a name='TinyLife_Objects_Person_HasEmotionModifier(TinyLife_Emotions_EmotionModifier)'></a>
## Person.HasEmotionModifier(EmotionModifier) Method
Returns whether this person has the given [EmotionModifier](EmotionModifier 'TinyLife.Emotions.EmotionModifier') in their [EmotionModifiers](Person#TinyLife_Objects_Person_EmotionModifiers 'TinyLife.Objects.Person.EmotionModifiers') list  
```csharp
public bool HasEmotionModifier(TinyLife.Emotions.EmotionModifier type);
```
#### Parameters
<a name='TinyLife_Objects_Person_HasEmotionModifier(TinyLife_Emotions_EmotionModifier)_type'></a>
`type` [EmotionModifier](EmotionModifier 'TinyLife.Emotions.EmotionModifier')  
The type of emotion modifier to query
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the emotion modifier is active
  
<a name='TinyLife_Objects_Person_HasHouseholdMember(System_Guid)'></a>
## Person.HasHouseholdMember(Guid) Method
Returns whether the given person [Id](MapObject#TinyLife_Objects_MapObject_Id 'TinyLife.Objects.MapObject.Id') is a part of this household  
```csharp
public bool HasHouseholdMember(System.Guid person);
```
#### Parameters
<a name='TinyLife_Objects_Person_HasHouseholdMember(System_Guid)_person'></a>
`person` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The unique id of the person to query
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if the person is part of this household, false otherwise
  
<a name='TinyLife_Objects_Person_HasHouseholdMember(TinyLife_Objects_Person)'></a>
## Person.HasHouseholdMember(Person) Method
Returns whether the given person [Id](MapObject#TinyLife_Objects_MapObject_Id 'TinyLife.Objects.MapObject.Id') is a part of this household  
```csharp
public bool HasHouseholdMember(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_Objects_Person_HasHouseholdMember(TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The unique id of the person to query
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if the person is part of this household, false otherwise
  
<a name='TinyLife_Objects_Person_HasPersonality(TinyLife_PersonalityType)'></a>
## Person.HasPersonality(PersonalityType) Method
Returns whether this person has the given [PersonalityType](PersonalityType 'TinyLife.PersonalityType')
```csharp
public bool HasPersonality(TinyLife.PersonalityType type);
```
#### Parameters
<a name='TinyLife_Objects_Person_HasPersonality(TinyLife_PersonalityType)_type'></a>
`type` [PersonalityType](PersonalityType 'TinyLife.PersonalityType')  
The personality type to query
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if this person has this personality type, false otherwise
  
<a name='TinyLife_Objects_Person_HasSkillLevel(TinyLife_Skills_SkillType_int)'></a>
## Person.HasSkillLevel(SkillType, int) Method
Returns whether this person has a [Skill](Skill 'TinyLife.Skills.Skill') of the given type and whether its value is high enough.  
```csharp
public bool HasSkillLevel(TinyLife.Skills.SkillType type, int level);
```
#### Parameters
<a name='TinyLife_Objects_Person_HasSkillLevel(TinyLife_Skills_SkillType_int)_type'></a>
`type` [SkillType](SkillType 'TinyLife.Skills.SkillType')  
The type of skill to query
  
<a name='TinyLife_Objects_Person_HasSkillLevel(TinyLife_Skills_SkillType_int)_level'></a>
`level` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The level that the skill has to be
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if the person has this skill level, false otherwise
  
<a name='TinyLife_Objects_Person_Intersects(MLEM_Misc_RectangleF)'></a>
## Person.Intersects(RectangleF) Method
Returns whether this map object intersects with the given rectangle.  
This is used for [GetObjects&lt;T&gt;(RectangleF)](Map#TinyLife_World_Map_GetObjects_T_(MLEM_Misc_RectangleF) 'TinyLife.World.Map.GetObjects&lt;T&gt;(MLEM.Misc.RectangleF)')
```csharp
public override bool Intersects(MLEM.Misc.RectangleF rectangle);
```
#### Parameters
<a name='TinyLife_Objects_Person_Intersects(MLEM_Misc_RectangleF)_rectangle'></a>
`rectangle` [MLEM.Misc.RectangleF](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.RectangleF 'MLEM.Misc.RectangleF')  
The area that should be checked for
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if this object intersects with the given rectangle
  
<a name='TinyLife_Objects_Person_IsCloseForTalking(Microsoft_Xna_Framework_Vector2)'></a>
## Person.IsCloseForTalking(Vector2) Method
Returns true if [pos](Person#TinyLife_Objects_Person_IsCloseForTalking(Microsoft_Xna_Framework_Vector2)_pos 'TinyLife.Objects.Person.IsCloseForTalking(Microsoft.Xna.Framework.Vector2).pos') is considered close enough for talking.  
For a person to be close enough for talking, they have to be at least 0.25 and at most 2.5 tiles away and in the same [Room](Room 'TinyLife.World.Room').  
```csharp
public bool IsCloseForTalking(Microsoft.Xna.Framework.Vector2 pos);
```
#### Parameters
<a name='TinyLife_Objects_Person_IsCloseForTalking(Microsoft_Xna_Framework_Vector2)_pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position of the person to query closeness for
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the person is close enough to talk to
  
<a name='TinyLife_Objects_Person_IsLotVisible(TinyLife_World_Lot)'></a>
## Person.IsLotVisible(Lot) Method
Returns whether the given lot is considered visible to this household  
Note that passing this household's [Lot](Household#TinyLife_World_Household_Lot 'TinyLife.World.Household.Lot') will always cause this method to return true.  
```csharp
public bool IsLotVisible(TinyLife.World.Lot lot);
```
#### Parameters
<a name='TinyLife_Objects_Person_IsLotVisible(TinyLife_World_Lot)_lot'></a>
`lot` [Lot](Lot 'TinyLife.World.Lot')  
The lot to query
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the lot is visible
  
<a name='TinyLife_Objects_Person_LowerEmotion(TinyLife_Emotions_EmotionType_float_TinyLife_GameSpeed)'></a>
## Person.LowerEmotion(EmotionType, float, GameSpeed) Method
Lowers any [EmotionModifiers](Person#TinyLife_Objects_Person_EmotionModifiers 'TinyLife.Objects.Person.EmotionModifiers') of the given [EmotionType](EmotionType 'TinyLife.Emotions.EmotionType') by the given percentage.  
Each modifier's [Time](EmotionModifier_Instance#TinyLife_Emotions_EmotionModifier_Instance_Time 'TinyLife.Emotions.EmotionModifier.Instance.Time') will be lowered by the percentage of their [TotalTime](EmotionModifier_Instance#TinyLife_Emotions_EmotionModifier_Instance_TotalTime 'TinyLife.Emotions.EmotionModifier.Instance.TotalTime').  
```csharp
public bool LowerEmotion(TinyLife.Emotions.EmotionType type, float percentage, TinyLife.GameSpeed speed=TinyLife.GameSpeed.Regular);
```
#### Parameters
<a name='TinyLife_Objects_Person_LowerEmotion(TinyLife_Emotions_EmotionType_float_TinyLife_GameSpeed)_type'></a>
`type` [EmotionType](EmotionType 'TinyLife.Emotions.EmotionType')  
The type of emotion to lower
  
<a name='TinyLife_Objects_Person_LowerEmotion(TinyLife_Emotions_EmotionType_float_TinyLife_GameSpeed)_percentage'></a>
`percentage` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The percentage to lower the emotion by
  
<a name='TinyLife_Objects_Person_LowerEmotion(TinyLife_Emotions_EmotionType_float_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's current speed, or [Regular](GameSpeed#TinyLife_GameSpeed_Regular 'TinyLife.GameSpeed.Regular') by default
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the emotion could be lowered, or this person had no emotion modifiers of the given type
  
<a name='TinyLife_Objects_Person_LowerEmotionModifier(TinyLife_Emotions_EmotionModifier_float_TinyLife_GameSpeed)'></a>
## Person.LowerEmotionModifier(EmotionModifier, float, GameSpeed) Method
Lowers the specified emotion modifier by the specified percentage.  
This differs from [LowerEmotion(EmotionType, float, GameSpeed)](Person#TinyLife_Objects_Person_LowerEmotion(TinyLife_Emotions_EmotionType_float_TinyLife_GameSpeed) 'TinyLife.Objects.Person.LowerEmotion(TinyLife.Emotions.EmotionType, float, TinyLife.GameSpeed)') in that only the specific modifier is lowered.  
```csharp
public bool LowerEmotionModifier(TinyLife.Emotions.EmotionModifier modifier, float percentage, TinyLife.GameSpeed speed=TinyLife.GameSpeed.Regular);
```
#### Parameters
<a name='TinyLife_Objects_Person_LowerEmotionModifier(TinyLife_Emotions_EmotionModifier_float_TinyLife_GameSpeed)_modifier'></a>
`modifier` [EmotionModifier](EmotionModifier 'TinyLife.Emotions.EmotionModifier')  
The emotion modifier to lower
  
<a name='TinyLife_Objects_Person_LowerEmotionModifier(TinyLife_Emotions_EmotionModifier_float_TinyLife_GameSpeed)_percentage'></a>
`percentage` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The percentage to lower the emotion by
  
<a name='TinyLife_Objects_Person_LowerEmotionModifier(TinyLife_Emotions_EmotionModifier_float_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's current speed, or [Regular](GameSpeed#TinyLife_GameSpeed_Regular 'TinyLife.GameSpeed.Regular') by default
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the emotion could be lowered, or this person had no emotion modifiers of the given type
  
<a name='TinyLife_Objects_Person_OccupyActionSpot(TinyLife_Objects_Furniture_TinyLife_Objects_ActionSpot_bool_System_Nullable_MLEM_Misc_Direction2_)'></a>
## Person.OccupyActionSpot(Furniture, ActionSpot, bool, Nullable&lt;Direction2&gt;) Method
Causes the given action spot of the given furniture to be marked as occupied.  
Optionally, the [VisualPosition](Person#TinyLife_Objects_Person_VisualPosition 'TinyLife.Objects.Person.VisualPosition') can also be changed, causing this person to look as if they were sitting, standing or laying on the furniture.  
Note that the values set in this method are reset every [Update(GameTime, TimeSpan, GameSpeed)](Person#TinyLife_Objects_Person_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Objects.Person.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') call.  
```csharp
public void OccupyActionSpot(TinyLife.Objects.Furniture furniture, TinyLife.Objects.ActionSpot spot, bool enterSpot, System.Nullable<MLEM.Misc.Direction2> rotation=null);
```
#### Parameters
<a name='TinyLife_Objects_Person_OccupyActionSpot(TinyLife_Objects_Furniture_TinyLife_Objects_ActionSpot_bool_System_Nullable_MLEM_Misc_Direction2_)_furniture'></a>
`furniture` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The furniture to occupy
  
<a name='TinyLife_Objects_Person_OccupyActionSpot(TinyLife_Objects_Furniture_TinyLife_Objects_ActionSpot_bool_System_Nullable_MLEM_Misc_Direction2_)_spot'></a>
`spot` [ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot')  
The action spot to occupy on the furniture
  
<a name='TinyLife_Objects_Person_OccupyActionSpot(TinyLife_Objects_Furniture_TinyLife_Objects_ActionSpot_bool_System_Nullable_MLEM_Misc_Direction2_)_enterSpot'></a>
`enterSpot` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the visual position should be updated to enter the spot
  
<a name='TinyLife_Objects_Person_OccupyActionSpot(TinyLife_Objects_Furniture_TinyLife_Objects_ActionSpot_bool_System_Nullable_MLEM_Misc_Direction2_)_rotation'></a>
`rotation` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The rotation that this person should get, or null to use the spot's default rotation
  
  
<a name='TinyLife_Objects_Person_OccupyFreeActionSpot(TinyLife_Objects_Furniture_TinyLife_Objects_ObjectCategory_bool_System_Nullable_MLEM_Misc_Direction2_)'></a>
## Person.OccupyFreeActionSpot(Furniture, ObjectCategory, bool, Nullable&lt;Direction2&gt;) Method
This is a shorthand method for [GetFreeActionSpot(Person, ObjectCategory)](Furniture#TinyLife_Objects_Furniture_GetFreeActionSpot(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory) 'TinyLife.Objects.Furniture.GetFreeActionSpot(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)') and [OccupyActionSpot(Furniture, ActionSpot, bool, Nullable&lt;Direction2&gt;)](Person#TinyLife_Objects_Person_OccupyActionSpot(TinyLife_Objects_Furniture_TinyLife_Objects_ActionSpot_bool_System_Nullable_MLEM_Misc_Direction2_) 'TinyLife.Objects.Person.OccupyActionSpot(TinyLife.Objects.Furniture, TinyLife.Objects.ActionSpot, bool, System.Nullable&lt;MLEM.Misc.Direction2&gt;)').  
Note that this method needs to be called every update frame for the person to keep occupying the action spot.  
```csharp
public bool OccupyFreeActionSpot(TinyLife.Objects.Furniture furniture, TinyLife.Objects.ObjectCategory context=null, bool enter=false, System.Nullable<MLEM.Misc.Direction2> rotation=null);
```
#### Parameters
<a name='TinyLife_Objects_Person_OccupyFreeActionSpot(TinyLife_Objects_Furniture_TinyLife_Objects_ObjectCategory_bool_System_Nullable_MLEM_Misc_Direction2_)_furniture'></a>
`furniture` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The furniture whose object spot to occupy
  
<a name='TinyLife_Objects_Person_OccupyFreeActionSpot(TinyLife_Objects_Furniture_TinyLife_Objects_ObjectCategory_bool_System_Nullable_MLEM_Misc_Direction2_)_context'></a>
`context` [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
The category that the action spot should have
  
<a name='TinyLife_Objects_Person_OccupyFreeActionSpot(TinyLife_Objects_Furniture_TinyLife_Objects_ObjectCategory_bool_System_Nullable_MLEM_Misc_Direction2_)_enter'></a>
`enter` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the action spot should be entered
  
<a name='TinyLife_Objects_Person_OccupyFreeActionSpot(TinyLife_Objects_Furniture_TinyLife_Objects_ObjectCategory_bool_System_Nullable_MLEM_Misc_Direction2_)_rotation'></a>
`rotation` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The rotation that the person should have, or the action spot's rotation by default
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not we were able to occupy a free action spot
  
<a name='TinyLife_Objects_Person_OnCameraRotationChanged(MLEM_Misc_Direction2_MLEM_Misc_Direction2)'></a>
## Person.OnCameraRotationChanged(Direction2, Direction2) Method
This method is invoked when the game's camera rotation changes.  
Additionally, the old and new rotations are passed.  
```csharp
public override void OnCameraRotationChanged(MLEM.Misc.Direction2 oldRotation, MLEM.Misc.Direction2 newRotation);
```
#### Parameters
<a name='TinyLife_Objects_Person_OnCameraRotationChanged(MLEM_Misc_Direction2_MLEM_Misc_Direction2)_oldRotation'></a>
`oldRotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The old camera rotation
  
<a name='TinyLife_Objects_Person_OnCameraRotationChanged(MLEM_Misc_Direction2_MLEM_Misc_Direction2)_newRotation'></a>
`newRotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The new camera rotation
  
  
<a name='TinyLife_Objects_Person_RemoveEmotion(TinyLife_Emotions_EmotionModifier)'></a>
## Person.RemoveEmotion(EmotionModifier) Method
Removes the given [EmotionModifier](EmotionModifier 'TinyLife.Emotions.EmotionModifier') from this person's [EmotionModifiers](Person#TinyLife_Objects_Person_EmotionModifiers 'TinyLife.Objects.Person.EmotionModifiers')
```csharp
public bool RemoveEmotion(TinyLife.Emotions.EmotionModifier type);
```
#### Parameters
<a name='TinyLife_Objects_Person_RemoveEmotion(TinyLife_Emotions_EmotionModifier)_type'></a>
`type` [EmotionModifier](EmotionModifier 'TinyLife.Emotions.EmotionModifier')  
The type of emotion to remove
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the emotion could be removed (or wasn't contained in the first place)
  
<a name='TinyLife_Objects_Person_ResetToStatic(bool)'></a>
## Person.ResetToStatic(bool) Method
Resets this person to a static version of itself.  
This action clears [AllActions](Person#TinyLife_Objects_Person_AllActions 'TinyLife.Objects.Person.AllActions'), clears the [LastVisitedLot](Person#TinyLife_Objects_Person_LastVisitedLot 'TinyLife.Objects.Person.LastVisitedLot'), resets all [Relationships](Person#TinyLife_Objects_Person_Relationships 'TinyLife.Objects.Person.Relationships') and restores all [Needs](Person#TinyLife_Objects_Person_Needs 'TinyLife.Objects.Person.Needs') to their default value.  
This method is used by map and household ex- and imports.  
```csharp
public void ResetToStatic(bool resetRelationships);
```
#### Parameters
<a name='TinyLife_Objects_Person_ResetToStatic(bool)_resetRelationships'></a>
`resetRelationships` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not relationships should be reset or not
  
  
<a name='TinyLife_Objects_Person_RestoreNeed(TinyLife_NeedType_float_TinyLife_GameSpeed)'></a>
## Person.RestoreNeed(NeedType, float, GameSpeed) Method
Restores this person's [Need](Need 'TinyLife.Need') of the given type by the given amount  
```csharp
public void RestoreNeed(TinyLife.NeedType type, float amount, TinyLife.GameSpeed speed=TinyLife.GameSpeed.Regular);
```
#### Parameters
<a name='TinyLife_Objects_Person_RestoreNeed(TinyLife_NeedType_float_TinyLife_GameSpeed)_type'></a>
`type` [NeedType](NeedType 'TinyLife.NeedType')  
The type of need to restore
  
<a name='TinyLife_Objects_Person_RestoreNeed(TinyLife_NeedType_float_TinyLife_GameSpeed)_amount'></a>
`amount` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The amount to restore this need by
  
<a name='TinyLife_Objects_Person_RestoreNeed(TinyLife_NeedType_float_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The speed that the need gain should be influenced by
  
  
<a name='TinyLife_Objects_Person_SetCurrentOutfit(int)'></a>
## Person.SetCurrentOutfit(int) Method
Sets this person's [CurrentOutfitIndex](Person#TinyLife_Objects_Person_CurrentOutfitIndex 'TinyLife.Objects.Person.CurrentOutfitIndex') to the given index.  
Additionally, this method updates this person's animation and portrait to the new outfit.  
```csharp
public void SetCurrentOutfit(int index);
```
#### Parameters
<a name='TinyLife_Objects_Person_SetCurrentOutfit(int)_index'></a>
`index` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The index to set
  
  
<a name='TinyLife_Objects_Person_SetCurrentOutfit(TinyLife_Objects_ClothesIntention_float)'></a>
## Person.SetCurrentOutfit(ClothesIntention, float) Method
Sets the current outfit to an outfit that matches the given [ClothesIntention](ClothesIntention 'TinyLife.Objects.ClothesIntention').  
This method returns whether [GetMatchingOutfit(ClothesIntention, float)](Person#TinyLife_Objects_Person_GetMatchingOutfit(TinyLife_Objects_ClothesIntention_float) 'TinyLife.Objects.Person.GetMatchingOutfit(TinyLife.Objects.ClothesIntention, float)') returned a valid outfit index or if no matching outfit could be found.  
```csharp
public bool SetCurrentOutfit(TinyLife.Objects.ClothesIntention intention, float requiredMatchPercentage=0f);
```
#### Parameters
<a name='TinyLife_Objects_Person_SetCurrentOutfit(TinyLife_Objects_ClothesIntention_float)_intention'></a>
`intention` [ClothesIntention](ClothesIntention 'TinyLife.Objects.ClothesIntention')  
The intention to match the best outfit to
  
<a name='TinyLife_Objects_Person_SetCurrentOutfit(TinyLife_Objects_ClothesIntention_float)_requiredMatchPercentage'></a>
`requiredMatchPercentage` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
An optional minimum percentage that the returned outfit needs to have. If this is greater than 0, this method can return false, meaning no outfit is sufficiently matching.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if an outfit could be found, or false if [requiredMatchPercentage](Person#TinyLife_Objects_Person_SetCurrentOutfit(TinyLife_Objects_ClothesIntention_float)_requiredMatchPercentage 'TinyLife.Objects.Person.SetCurrentOutfit(TinyLife.Objects.ClothesIntention, float).requiredMatchPercentage') is greater than 0 and no sufficiently matching outfit could be found
  
<a name='TinyLife_Objects_Person_SetHeldObject(TinyLife_Objects_Furniture)'></a>
## Person.SetHeldObject(Furniture) Method
Sets this person's held object to the given instance.  
Note that this resets the [Furniture](Furniture 'TinyLife.Objects.Furniture')'s position to -1, -1.  
```csharp
public void SetHeldObject(TinyLife.Objects.Furniture furniture);
```
#### Parameters
<a name='TinyLife_Objects_Person_SetHeldObject(TinyLife_Objects_Furniture)_furniture'></a>
`furniture` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The furniture to hold
  
  
<a name='TinyLife_Objects_Person_SetHeldObject_T_(TinyLife_Objects_FurnitureType_int___System_Nullable_System_Guid_)'></a>
## Person.SetHeldObject&lt;T&gt;(FurnitureType, int[], Nullable&lt;Guid&gt;) Method
Sets the person's held object to the given furniture type, with the given data, and returns the created instance.  
```csharp
public T SetHeldObject<T>(TinyLife.Objects.FurnitureType type, int[] colors=null, System.Nullable<System.Guid> id=null)
    where T : TinyLife.Objects.Furniture;
```
#### Type parameters
<a name='TinyLife_Objects_Person_SetHeldObject_T_(TinyLife_Objects_FurnitureType_int___System_Nullable_System_Guid_)_T'></a>
`T`  
The type that the created furniture is expected to have
  
#### Parameters
<a name='TinyLife_Objects_Person_SetHeldObject_T_(TinyLife_Objects_FurnitureType_int___System_Nullable_System_Guid_)_type'></a>
`type` [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')  
The type of furniture to construct
  
<a name='TinyLife_Objects_Person_SetHeldObject_T_(TinyLife_Objects_FurnitureType_int___System_Nullable_System_Guid_)_colors'></a>
`colors` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The colors that the constructed furniture should have, or null to use the defaults
  
<a name='TinyLife_Objects_Person_SetHeldObject_T_(TinyLife_Objects_FurnitureType_int___System_Nullable_System_Guid_)_id'></a>
`id` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The id that this furniture should have, or null to choose a random one
  
#### Returns
[T](Person#TinyLife_Objects_Person_SetHeldObject_T_(TinyLife_Objects_FurnitureType_int___System_Nullable_System_Guid_)_T 'TinyLife.Objects.Person.SetHeldObject&lt;T&gt;(TinyLife.Objects.FurnitureType, int[], System.Nullable&lt;System.Guid&gt;).T')  
The created furniture instance
  
<a name='TinyLife_Objects_Person_SetJob(TinyLife_Goals_JobType)'></a>
## Person.SetJob(JobType) Method
Sets this person's current [Job](Person#TinyLife_Objects_Person_Job 'TinyLife.Objects.Person.Job').  
If null is passed, the person's job gets removed.  
```csharp
public void SetJob(TinyLife.Goals.JobType type);
```
#### Parameters
<a name='TinyLife_Objects_Person_SetJob(TinyLife_Goals_JobType)_type'></a>
`type` [JobType](JobType 'TinyLife.Goals.JobType')  
The job to start
  
  
<a name='TinyLife_Objects_Person_Speak(TinyLife_Objects_SpeakStyle_float_float)'></a>
## Person.Speak(SpeakStyle, float, float) Method
Causes this person to play speaking sounds with their [VoicePitch](Person#TinyLife_Objects_Person_VoicePitch 'TinyLife.Objects.Person.VoicePitch') applied for the given amount of time  
```csharp
public void Speak(TinyLife.Objects.SpeakStyle possibleStyles, float minimumSeconds=1f, float maximumSeconds=3f);
```
#### Parameters
<a name='TinyLife_Objects_Person_Speak(TinyLife_Objects_SpeakStyle_float_float)_possibleStyles'></a>
`possibleStyles` [SpeakStyle](SpeakStyle 'TinyLife.Objects.SpeakStyle')  
The speak styles to choose sounds from, can be a combined flag
  
<a name='TinyLife_Objects_Person_Speak(TinyLife_Objects_SpeakStyle_float_float)_minimumSeconds'></a>
`minimumSeconds` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The minimum amount of time, in seconds, to speak for
  
<a name='TinyLife_Objects_Person_Speak(TinyLife_Objects_SpeakStyle_float_float)_maximumSeconds'></a>
`maximumSeconds` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The maximum amount of time, in seconds, to speak for
  
  
<a name='TinyLife_Objects_Person_StartProject(TinyLife_Goals_Project)'></a>
## Person.StartProject(Project) Method
Starts a new project, adding it to the [Projects](Person#TinyLife_Objects_Person_Projects 'TinyLife.Objects.Person.Projects') list of this person  
```csharp
public TinyLife.Goals.Project StartProject(TinyLife.Goals.Project project);
```
#### Parameters
<a name='TinyLife_Objects_Person_StartProject(TinyLife_Goals_Project)_project'></a>
`project` [Project](Project 'TinyLife.Goals.Project')  
The project to start
  
#### Returns
[Project](Project 'TinyLife.Goals.Project')  
The project that was passed, for chaining
  
<a name='TinyLife_Objects_Person_StopEmoting()'></a>
## Person.StopEmoting() Method
Causes this person to stop displaying the current emote immediately  
```csharp
public void StopEmoting();
```
  
<a name='TinyLife_Objects_Person_StopSpeaking()'></a>
## Person.StopSpeaking() Method
Causes this person to stop speaking, resetting their [CurrentSpeakStyle](Person#TinyLife_Objects_Person_CurrentSpeakStyle 'TinyLife.Objects.Person.CurrentSpeakStyle') and interrupting any currently playing speak sounds  
```csharp
public void StopSpeaking();
```
  
<a name='TinyLife_Objects_Person_ToCreatedByString()'></a>
## Person.ToCreatedByString() Method
Returns a string representation of this person using the localized "Created by:" prefix  
```csharp
public string ToCreatedByString();
```
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
A "created by" string
  
<a name='TinyLife_Objects_Person_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)'></a>
## Person.Update(GameTime, TimeSpan, GameSpeed) Method
The update method, which is called every update frame by the underlying [Map](Map 'TinyLife.World.Map')
```csharp
public void Update(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife_Objects_Person_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time
  
<a name='TinyLife_Objects_Person_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed since the last call
  
<a name='TinyLife_Objects_Person_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's speed
  

Implements [Update(GameTime, TimeSpan, GameSpeed)](IUpdatingObject#TinyLife_Objects_IUpdatingObject_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Objects.IUpdatingObject.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')  
  
<a name='TinyLife_Objects_Person_Validate()'></a>
## Person.Validate() Method
This method is called when this object is loaded from disk.  
Returning false on this method causes the object to be removed from the map.  
By default, this method invokes [OnValidated](MapObject#TinyLife_Objects_MapObject_OnValidated 'TinyLife.Objects.MapObject.OnValidated') and [OnEventsAttachable](MapObject#TinyLife_Objects_MapObject_OnEventsAttachable 'TinyLife.Objects.MapObject.OnEventsAttachable').  
```csharp
public override bool Validate();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
false if the object is not valid, true otherwise
  
<a name='TinyLife_Objects_Person_VisitLot(TinyLife_World_Lot)'></a>
## Person.VisitLot(Lot) Method
Marks the given lot as visited, setting [LotVisitCooldown](Person#TinyLife_Objects_Person_LotVisitCooldown 'TinyLife.Objects.Person.LotVisitCooldown') to 4 hours if the lot is the person's home lot, and 2 otherwise  
The passed lot is additionally marked as visible using [MarkLotVisible(Lot)](Household#TinyLife_World_Household_MarkLotVisible(TinyLife_World_Lot) 'TinyLife.World.Household.MarkLotVisible(TinyLife.World.Lot)'),  
```csharp
public void VisitLot(TinyLife.World.Lot lot);
```
#### Parameters
<a name='TinyLife_Objects_Person_VisitLot(TinyLife_World_Lot)_lot'></a>
`lot` [Lot](Lot 'TinyLife.World.Lot')  
The lot to mark as visited
  
  
### Events
<a name='TinyLife_Objects_Person_OnActionsChanged'></a>
## Person.OnActionsChanged Event
An event that is invoked when the [CurrentActions](Person#TinyLife_Objects_Person_CurrentActions 'TinyLife.Objects.Person.CurrentActions') or [ActionQueue](Person#TinyLife_Objects_Person_ActionQueue 'TinyLife.Objects.Person.ActionQueue') of this person changed  
This event can be subscribed to using [OnEventsAttachable](MapObject#TinyLife_Objects_MapObject_OnEventsAttachable 'TinyLife.Objects.MapObject.OnEventsAttachable').  
```csharp
public event OnActionsChanged;
```
#### Event Type
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[Person](Person 'TinyLife.Objects.Person')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
<a name='TinyLife_Objects_Person_OnActionsCompleted'></a>
## Person.OnActionsCompleted Event
An event that is invoked when an [Action](Action 'TinyLife.Actions.Action') is completed, no matter the resulting [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType').  
This event can be subscribed to using [OnEventsAttachable](MapObject#TinyLife_Objects_MapObject_OnEventsAttachable 'TinyLife.Objects.MapObject.OnEventsAttachable').  
```csharp
public event OnActionsCompleted;
```
#### Event Type
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[Action](Action 'TinyLife.Actions.Action')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='TinyLife_Objects_Person_OnActionUpdated'></a>
## Person.OnActionUpdated Event
An event that is invoked when an [Action](Action 'TinyLife.Actions.Action') is updated in [Update(GameTime, TimeSpan, GameSpeed)](Action#TinyLife_Actions_Action_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Actions.Action.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)').  
This event can be subscribed to using [OnEventsAttachable](MapObject#TinyLife_Objects_MapObject_OnEventsAttachable 'TinyLife.Objects.MapObject.OnEventsAttachable').  
```csharp
public event OnActionUpdated;
```
#### Event Type
[ActionUpdateDelegate(Action, GameTime, TimeSpan, GameSpeed, EventPhase)](Person_ActionUpdateDelegate(Action_GameTime_TimeSpan_GameSpeed_EventPhase) 'TinyLife.Objects.Person.ActionUpdateDelegate(TinyLife.Actions.Action, Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, TinyLife.Mods.EventPhase)')
  
<a name='TinyLife_Objects_Person_OnEmotionChanged'></a>
## Person.OnEmotionChanged Event
An event that is invoked when the [Emotion](Person#TinyLife_Objects_Person_Emotion 'TinyLife.Objects.Person.Emotion') changes.  
This event can be subscribed to using [OnEventsAttachable](MapObject#TinyLife_Objects_MapObject_OnEventsAttachable 'TinyLife.Objects.MapObject.OnEventsAttachable').  
```csharp
public event OnEmotionChanged;
```
#### Event Type
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[Person](Person 'TinyLife.Objects.Person')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
<a name='TinyLife_Objects_Person_OnEmotionModifiersChanged'></a>
## Person.OnEmotionModifiersChanged Event
An event that is invoked when the [EmotionModifiers](Person#TinyLife_Objects_Person_EmotionModifiers 'TinyLife.Objects.Person.EmotionModifiers') change.  
This event can be subscribed to using [OnEventsAttachable](MapObject#TinyLife_Objects_MapObject_OnEventsAttachable 'TinyLife.Objects.MapObject.OnEventsAttachable').  
```csharp
public event OnEmotionModifiersChanged;
```
#### Event Type
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[Person](Person 'TinyLife.Objects.Person')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
<a name='TinyLife_Objects_Person_OnGetEfficiencyModifier'></a>
## Person.OnGetEfficiencyModifier Event
An event that is invoked at the end of [GetEfficiencyModifier(SkillType, float)](Person#TinyLife_Objects_Person_GetEfficiencyModifier(TinyLife_Skills_SkillType_float) 'TinyLife.Objects.Person.GetEfficiencyModifier(TinyLife.Skills.SkillType, float)'), after the default efficiency modifier is evaulated.  
This event can be used to change this person's efficiency based on additional mod factors.  
This event can be subscribed to using [OnEventsAttachable](MapObject#TinyLife_Objects_MapObject_OnEventsAttachable 'TinyLife.Objects.MapObject.OnEventsAttachable').  
```csharp
public event OnGetEfficiencyModifier;
```
#### Event Type
[EfficiencyModifierDelegate(SkillType, float, float)](Person_EfficiencyModifierDelegate(SkillType_float_float) 'TinyLife.Objects.Person.EfficiencyModifierDelegate(TinyLife.Skills.SkillType, float, float)')
  
<a name='TinyLife_Objects_Person_OnGetPassiveActionPriority'></a>
## Person.OnGetPassiveActionPriority Event
An event that is invoked at the end of [GetPassiveActionPriority(ActionType)](Person#TinyLife_Objects_Person_GetPassiveActionPriority(TinyLife_Actions_ActionType) 'TinyLife.Objects.Person.GetPassiveActionPriority(TinyLife.Actions.ActionType)'), after the default action priority is evaulated.  
This event can be used to change the action priority based on additional mod factors.  
This event can be subscribed to using [OnEventsAttachable](MapObject#TinyLife_Objects_MapObject_OnEventsAttachable 'TinyLife.Objects.MapObject.OnEventsAttachable').  
```csharp
public event OnGetPassiveActionPriority;
```
#### Event Type
[PassiveActionPriorityDelegate(ActionType, float)](Person_PassiveActionPriorityDelegate(ActionType_float) 'TinyLife.Objects.Person.PassiveActionPriorityDelegate(TinyLife.Actions.ActionType, float)')
  
<a name='TinyLife_Objects_Person_OnGetWalkSpeed'></a>
## Person.OnGetWalkSpeed Event
An event that is invoked at the end of [GetWalkSpeed()](Person#TinyLife_Objects_Person_GetWalkSpeed() 'TinyLife.Objects.Person.GetWalkSpeed()'), after the default walk speed is evaluated.  
This event can be used to change this person's walk speed based on additional mod factors.  
This event can be subscribed to using [OnEventsAttachable](MapObject#TinyLife_Objects_MapObject_OnEventsAttachable 'TinyLife.Objects.MapObject.OnEventsAttachable').  
```csharp
public event OnGetWalkSpeed;
```
#### Event Type
[WalkSpeedDelegate(float)](Person_WalkSpeedDelegate(float) 'TinyLife.Objects.Person.WalkSpeedDelegate(float)')
  
<a name='TinyLife_Objects_Person_OnJobChanged'></a>
## Person.OnJobChanged Event
An event that is invoked when the [Job](Person#TinyLife_Objects_Person_Job 'TinyLife.Objects.Person.Job') changes.  
This event can be subscribed to using [OnEventsAttachable](MapObject#TinyLife_Objects_MapObject_OnEventsAttachable 'TinyLife.Objects.MapObject.OnEventsAttachable').  
```csharp
public event OnJobChanged;
```
#### Event Type
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[Person](Person 'TinyLife.Objects.Person')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
<a name='TinyLife_Objects_Person_OnNewSkillLearned'></a>
## Person.OnNewSkillLearned Event
An event that is invoked when the [Skills](Person#TinyLife_Objects_Person_Skills 'TinyLife.Objects.Person.Skills') list gains a new entry, meaning the person learned a new skill  
This event can be subscribed to using [OnEventsAttachable](MapObject#TinyLife_Objects_MapObject_OnEventsAttachable 'TinyLife.Objects.MapObject.OnEventsAttachable').  
```csharp
public event OnNewSkillLearned;
```
#### Event Type
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[Person](Person 'TinyLife.Objects.Person')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
<a name='TinyLife_Objects_Person_OnOutfitChanged'></a>
## Person.OnOutfitChanged Event
An event that is invoked when this person's [CurrentOutfitIndex](Person#TinyLife_Objects_Person_CurrentOutfitIndex 'TinyLife.Objects.Person.CurrentOutfitIndex') changes.  
This event can be subscribed to using [OnEventsAttachable](MapObject#TinyLife_Objects_MapObject_OnEventsAttachable 'TinyLife.Objects.MapObject.OnEventsAttachable').  
```csharp
public event OnOutfitChanged;
```
#### Event Type
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[Person](Person 'TinyLife.Objects.Person')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
