# [UnderlyingAction](./UnderlyingAction.md)

Namespace: [TinyLife]() > [Actions]()

Assembly: Tiny Life.dll

## Summary
An UnderlyingAction is a class that can instantiate a single [Action](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/UnderlyingAction.md) that will be executed as part of the action it is used in.  Note that, when using this class, [GameSpeed)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/UnderlyingAction/Update(Microsoft/Xna/Framework/GameTime,System/TimeSpan,TinyLife/GameSpeed).md) and [Person)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/UnderlyingAction/Validate(TinyLife/Objects/Person).md) have to be called in the appropriate places.

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| UnderlyingAction (  ) |  | 


## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Action | The underlying action.  This should be initialized using [ActionInfo)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/UnderlyingAction/Initialize(TinyLife/Actions/ActionType,TinyLife/Actions/ActionInfo).md). | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Initialize ( [`ActionType`](./ActionType.md), [`ActionInfo`](./ActionInfo.md) ) | Initializes the underlying action of this action | 
| Update ( [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`TimeSpan`](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan), [`GameSpeed`](./../GameSpeed.md) ) | Updates the [Action](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/UnderlyingAction.md), if it exists.  This action should be called in [GameSpeed)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action/Update(Microsoft/Xna/Framework/GameTime,System/TimeSpan,TinyLife/GameSpeed).md). | 
| Validate ( [`Person`](./../Objects/Person.md) ) | Validates this action container and its [Action](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/UnderlyingAction.md).  This method should be called in [Person)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action/Validate(TinyLife/Objects/Person).md). | 


