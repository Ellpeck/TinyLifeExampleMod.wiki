#### [Tiny Life](Home 'Home')
## TinyLife.Actions Namespace
### Classes

***
[Action](Action 'TinyLife.Actions.Action')

An action is something that a [Person](Person 'TinyLife.Objects.Person') does.  
An action is always derived from an underlying [ActionType](ActionType 'TinyLife.Actions.ActionType') that contains various action settings.  
Actions can be queued up for a person ([ActionQueue](Person#TinyLife_Objects_Person_ActionQueue 'TinyLife.Objects.Person.ActionQueue')) or currently active ([CurrentActions](Person#TinyLife_Objects_Person_CurrentActions 'TinyLife.Objects.Person.CurrentActions')).  
To create a more complex action, it is best to extend [MultiAction](MultiAction 'TinyLife.Actions.MultiAction').  

***
[ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')

An action info is a set of information that is required to execute an action  

***
[ActionType](ActionType 'TinyLife.Actions.ActionType')

Action types are blueprints for [Action](Action 'TinyLife.Actions.Action') instances which can be registered using [Register(TypeSettings)](ActionType#TinyLife_Actions_ActionType_Register(TinyLife_Actions_ActionType_TypeSettings) 'TinyLife.Actions.ActionType.Register(TinyLife.Actions.ActionType.TypeSettings)').  
An action type contains information about its action and can create an instance using [ConstructedType](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_ConstructedType 'TinyLife.Actions.ActionType.TypeSettings.ConstructedType').  

***
[ComputerAction](ComputerAction 'TinyLife.Actions.ComputerAction')

A multi action is an action that can have different actions executed before and/or after itself.  
This is quite useful if an action requires a [Person](Person 'TinyLife.Objects.Person') to go somewhere to pick up an item etc.  

***
[DriveAction](DriveAction 'TinyLife.Actions.DriveAction')

A pathfinding action is an action that first finds a path and then allows that path to be traversed.  
The pathfinding is done using [MLEM.Pathfinding.AStar2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Pathfinding.AStar2 'MLEM.Pathfinding.AStar2').  

***
[Emote](Emote 'TinyLife.Actions.Emote')

An emote is a graphic that can be displayed in a bubble over a [Person](Person 'TinyLife.Objects.Person'), usually as part of a conversation.  

***
[GetAndSitDownAction](GetAndSitDownAction 'TinyLife.Actions.GetAndSitDownAction')

A multi action is an action that can have different actions executed before and/or after itself.  
This is quite useful if an action requires a [Person](Person 'TinyLife.Objects.Person') to go somewhere to pick up an item etc.  

***
[GoHereAction](GoHereAction 'TinyLife.Actions.GoHereAction')

A multi action is an action that can have different actions executed before and/or after itself.  
This is quite useful if an action requires a [Person](Person 'TinyLife.Objects.Person') to go somewhere to pick up an item etc.  

***
[MultiAction](MultiAction 'TinyLife.Actions.MultiAction')

A multi action is an action that can have different actions executed before and/or after itself.  
This is quite useful if an action requires a [Person](Person 'TinyLife.Objects.Person') to go somewhere to pick up an item etc.  

***
[OutOfTownAction](OutOfTownAction 'TinyLife.Actions.OutOfTownAction')

An out-of-town action is an action where the [Person](Person 'TinyLife.Objects.Person') finds the closest exit road and then exits the city using that road.  
Out-of-town actions are things like going to work, where the destination location isn't visible to the player.  

***
[PathfindAction](PathfindAction 'TinyLife.Actions.PathfindAction')

A pathfinding action is an action that first finds a path and then allows that path to be traversed.  
The pathfinding is done using [MLEM.Pathfinding.AStar2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Pathfinding.AStar2 'MLEM.Pathfinding.AStar2').  

***
[SellAction](SellAction 'TinyLife.Actions.SellAction')

A multi action is an action that can have different actions executed before and/or after itself.  
This is quite useful if an action requires a [Person](Person 'TinyLife.Objects.Person') to go somewhere to pick up an item etc.  

***
[SitAction](SitAction 'TinyLife.Actions.SitAction')

A multi action is an action that can have different actions executed before and/or after itself.  
This is quite useful if an action requires a [Person](Person 'TinyLife.Objects.Person') to go somewhere to pick up an item etc.  

***
[SitAtDeskObjectAction](SitAtDeskObjectAction 'TinyLife.Actions.SitAtDeskObjectAction')

A multi action is an action that can have different actions executed before and/or after itself.  
This is quite useful if an action requires a [Person](Person 'TinyLife.Objects.Person') to go somewhere to pick up an item etc.  

***
[SocialAction](SocialAction 'TinyLife.Actions.SocialAction')

A social action is an action that involves two [Person](Person 'TinyLife.Objects.Person') instances.  
Before a social action "actually" starts, both parties have to have the action as their current action.  
For this to happen, the person that initiates the action follows the [Partner](SocialAction#TinyLife_Actions_SocialAction_Partner 'TinyLife.Actions.SocialAction.Partner') until they reach them (or give up).  

***
[TalkAction](TalkAction 'TinyLife.Actions.TalkAction')

TalkAction is a generic social action with a set of pre-defined parameters.  
Things like [PersonalityType](PersonalityType 'TinyLife.PersonalityType') and [TinyLife.Skills.SkillType.Charisma](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Skills.SkillType.Charisma 'TinyLife.Skills.SkillType.Charisma') automatically influence this interaction's [FriendshipGain](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_FriendshipGain 'TinyLife.Actions.TalkAction.TalkSettings.FriendshipGain') and [GoBadlyChance](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_GoBadlyChance 'TinyLife.Actions.TalkAction.TalkSettings.GoBadlyChance').  
[Create(string, Func&lt;Person,float&gt;, TalkSettings)](TalkAction#TinyLife_Actions_TalkAction_Create(string_System_Func_TinyLife_Objects_Person_float__TinyLife_Actions_TalkAction_TalkSettings) 'TinyLife.Actions.TalkAction.Create(string, System.Func&lt;TinyLife.Objects.Person,float&gt;, TinyLife.Actions.TalkAction.TalkSettings)') should be used to create a talk action.  

***
[TalkAction.TalkSettings](TalkAction_TalkSettings 'TinyLife.Actions.TalkAction.TalkSettings')

Additional settings for [TalkAction](TalkAction 'TinyLife.Actions.TalkAction'), used by [Create(string, Func&lt;Person,float&gt;, TalkSettings)](TalkAction#TinyLife_Actions_TalkAction_Create(string_System_Func_TinyLife_Objects_Person_float__TinyLife_Actions_TalkAction_TalkSettings) 'TinyLife.Actions.TalkAction.Create(string, System.Func&lt;TinyLife.Objects.Person,float&gt;, TinyLife.Actions.TalkAction.TalkSettings)')

***
[TellPeopleToLeaveRoomAction](TellPeopleToLeaveRoomAction 'TinyLife.Actions.TellPeopleToLeaveRoomAction')

An action is something that a [Person](Person 'TinyLife.Objects.Person') does.  
An action is always derived from an underlying [ActionType](ActionType 'TinyLife.Actions.ActionType') that contains various action settings.  
Actions can be queued up for a person ([ActionQueue](Person#TinyLife_Objects_Person_ActionQueue 'TinyLife.Objects.Person.ActionQueue')) or currently active ([CurrentActions](Person#TinyLife_Objects_Person_CurrentActions 'TinyLife.Objects.Person.CurrentActions')).  
To create a more complex action, it is best to extend [MultiAction](MultiAction 'TinyLife.Actions.MultiAction').  

***
[UnderlyingAction](UnderlyingAction 'TinyLife.Actions.UnderlyingAction')

An UnderlyingAction is a class that can instantiate a single [Action](UnderlyingAction#TinyLife_Actions_UnderlyingAction_Action 'TinyLife.Actions.UnderlyingAction.Action') that will be executed as part of the action it is used in.  
Note that, when using this class, [Update(GameTime, TimeSpan, GameSpeed)](UnderlyingAction#TinyLife_Actions_UnderlyingAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Actions.UnderlyingAction.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') and [Validate(Person)](UnderlyingAction#TinyLife_Actions_UnderlyingAction_Validate(TinyLife_Objects_Person) 'TinyLife.Actions.UnderlyingAction.Validate(TinyLife.Objects.Person)') have to be called in the appropriate places.  

***
[WalkAction](WalkAction 'TinyLife.Actions.WalkAction')

A pathfinding action is an action that first finds a path and then allows that path to be traversed.  
The pathfinding is done using [MLEM.Pathfinding.AStar2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Pathfinding.AStar2 'MLEM.Pathfinding.AStar2').  

***
[WatchTvAction](WatchTvAction 'TinyLife.Actions.WatchTvAction')

A multi action is an action that can have different actions executed before and/or after itself.  
This is quite useful if an action requires a [Person](Person 'TinyLife.Objects.Person') to go somewhere to pick up an item etc.  
### Structs

***
[ActionType.AiSettings](ActionType_AiSettings 'TinyLife.Actions.ActionType.AiSettings')

A set of settings that [TypeSettings](ActionType_TypeSettings 'TinyLife.Actions.ActionType.TypeSettings') uses to determine how [PersonAi](PersonAi 'TinyLife.Objects.PersonAi') should deal with this [ActionType](ActionType 'TinyLife.Actions.ActionType')

***
[ActionType.TypeSettings](ActionType_TypeSettings 'TinyLife.Actions.ActionType.TypeSettings')

A struct that contains information about an [ActionType](ActionType 'TinyLife.Actions.ActionType')

***
[ActionVariety](ActionVariety 'TinyLife.Actions.ActionVariety')

An action variety is a modification to a [ActionType](ActionType 'TinyLife.Actions.ActionType') that represents a slightly changed version of the generic action type.  
Action varieties are used, for example, by [TinyLife.Actions.ActionType.PrepareFood](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.ActionType.PrepareFood 'TinyLife.Actions.ActionType.PrepareFood') to determine the kind of food that should be prepared.  
### Enums

***
[Action.CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')

An enumeration that represents the various states that an [Action](Action 'TinyLife.Actions.Action') can be in.  

***
[ActionType.CanExecuteResult](ActionType_CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')

An enumeration that represents whether or not an action can be executed. This is used by [CanExecuteDelegate(ActionInfo, bool)](ActionType_CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)').  

***
[EmoteCategory](EmoteCategory 'TinyLife.Actions.EmoteCategory')

A flag enumeration that represents the types of [Emote](Emote 'TinyLife.Actions.Emote') that are available  

***
[WatchTvAction.Channel](WatchTvAction_Channel 'TinyLife.Actions.WatchTvAction.Channel')

An enumeration that represents channels that a tv can display in [WatchTvAction](WatchTvAction 'TinyLife.Actions.WatchTvAction')
### Delegates

***
[ActionType.CanExecuteDelegate(ActionInfo, bool)](ActionType_CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)')

A delegate method used for [CanExecute](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_CanExecute 'TinyLife.Actions.ActionType.TypeSettings.CanExecute')

***
[TalkAction.TalkSettings.EvaluationResult(SocialAction, float, float, float)](TalkAction_TalkSettings_EvaluationResult(SocialAction_float_float_float) 'TinyLife.Actions.TalkAction.TalkSettings.EvaluationResult(TinyLife.Actions.SocialAction, float, float, float)')

A delegate that is used for [Evaluate(SocialAction)](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_Evaluate(TinyLife_Actions_SocialAction) 'TinyLife.Actions.TalkAction.TalkSettings.Evaluate(TinyLife.Actions.SocialAction)')
