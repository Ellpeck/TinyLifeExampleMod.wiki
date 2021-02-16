# [SocialAction](./SocialAction.md)

Namespace: [TinyLife]() > [Actions]()

Assembly: Tiny Life.dll

Implements [IGenericDataHolder](./SocialAction.md)

## Summary
A social action is an action that involves two [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) instances.  Before a social action "actually" starts, both parties have to have the action as their current action.  For this to happen, the person that initiates the action follows the [Partner](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/SocialAction.md) until they reach them (or give up).

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| SocialAction ( [`ActionType`](./ActionType.md), [`ActionInfo`](./ActionInfo.md) ) |  | 


## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| ConversationTime | The amount of time that the actual conversation has been going on for.  This is the total amount of time ([ElapsedTime](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action.md)) minus the amount of time it took for the [IsMain](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/SocialAction.md)[Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) to reach the [Partner](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/SocialAction.md). | 
| IsMain | Whether or not this is the action that started the social interaction  The [PartnerAction](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/SocialAction.md) will always have the inverse value of this value. | 
| Partner | The [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) that we're interacting with | 
| PartnerAction | The [SocialAction](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/SocialAction.md) that the [Partner](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/SocialAction.md) of this action instantiated as part of the interaction | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| CanCancel ( [`Action`](./Action.md) ) |  | 
| CanMultitask ( [`Action`](./Action.md) ) |  | 
| GetDisplayName (  ) |  | 
| Initialize (  ) |  | 
| InvokeForBoth ( [`Action`](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2)\<[`Person`](./../Objects/Person.md), [`Person`](./../Objects/Person.md)> ) | Invokes the given action for both the [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) and the [Partner](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/SocialAction.md), passing both of them in the following way:  <code>  action(Person, Partner);  action(Partner, Person);  </code> | 
| IsCompleted (  ) |  | 
| OnCompleted ( [`CompletionType`](./SocialAction.md) ) |  | 
| Update ( [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`TimeSpan`](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan), [`GameSpeed`](./../GameSpeed.md) ) |  | 
| Validate ( [`Person`](./../Objects/Person.md) ) |  | 


