# [Person](./Person.md)

Namespace: [TinyLife]() > [Objects]()

Assembly: Tiny Life.dll

Implements [IGenericDataHolder](./Person.md), [IUpdatingObject](./IUpdatingObject.md)


## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Person ( [`Map`](./../World/Map.md), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2) ) |  | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| ActionQueue |  | 
| AnimateHeldObject |  | 
| CurrentActions |  | 
| CurrentPose |  | 
| EmotionModifiers |  | 
| FirstName |  | 
| LastBedSleptIn |  | 
| LastName |  | 
| Needs |  | 
| PersonalityTypes |  | 
| Portrait |  | 
| Relationships |  | 
| Rotation |  | 
| Skills |  | 
| WornClothes |  | 
| WornLayers |  | 


## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| AllActions |  | 
| CurrentEmote |  | 
| CurrentRoom |  | 
| CurrentRoomDecorativeRating |  | 
| DrawSize |  | 
| EmoteTime |  | 
| Emotion |  | 
| FullName |  | 
| Household |  | 
| IsMoving |  | 
| Job |  | 
| LastVisitedLot |  | 
| LotVisitCooldown |  | 
| OccupiedActionSpot |  | 
| OccupiedFurniture |  | 
| VisualPosition |  | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| AddEmotion ( [`EmotionModifier`](./../Emotions/EmotionModifier.md), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32), [`TimeSpan`](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan) ) |  | 
| CancelAction ( [`Action`](./../Actions/Action.md), [`Action`](./../Actions/Action.md), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) |  | 
| ChangeFriendship ( [`Person`](./Person.md), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single) ) |  | 
| ChangeRomance ( [`Person`](./Person.md), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single) ) |  | 
| CleanUpForDeletion (  ) |  | 
| DepleteNeed ( [`NeedType`](./../NeedType.md), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`GameSpeed`](./../GameSpeed.md) ) |  | 
| Die ( [`DeathReason`](./Person.md), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) |  | 
| DisplayEmote ( [`EmoteCategory`](./../Actions/EmoteCategory.md) ) |  | 
| Draw ( [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`SpriteBatch`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`Color`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color)> ) |  | 
| DrawUi ( [`SpriteBatch`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Direction2`](./Person.md) ) |  | 
| EnqueueAction ( [`ActionType`](./../Actions/ActionType.md), [`ActionInfo`](./../Actions/ActionInfo.md), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean), [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`ActionVariety`](./../Actions/ActionVariety.md)>, [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) |  | 
| FindPathAsync ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point), [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point), [`GetCost`](./Person.md)\<[`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point)>, [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean)> ) |  | 
| FocusCameraOnEvent (  ) |  | 
| GainSkill ( [`SkillType`](./../Skills/SkillType.md), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`GameSpeed`](./../GameSpeed.md) ) |  | 
| GetCategories ( [`Person`](./Person.md) ) |  | 
| GetEfficiencyModifier ( [`SkillType`](./../Skills/SkillType.md), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single) ) |  | 
| GetFreeTalkingSpot ( [`Person`](./Person.md) ) |  | 
| GetFreeTalkingSpots (  ) |  | 
| GetHeldActionInfo (  ) |  | 
| GetHeldObject (  ) |  | 
| GetHomeLocation (  ) |  | 
| GetHoverInfo (  ) |  | 
| GetNeed ( [`NeedType`](./../NeedType.md) ) |  | 
| GetNeedPercentage ( [`NeedType`](./../NeedType.md) ) |  | 
| GetRelationship ( [`Person`](./Person.md), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) |  | 
| GetRelationshipType ( [`Person`](./Person.md) ) |  | 
| GetSkillLevel ( [`SkillType`](./../Skills/SkillType.md) ) |  | 
| GetWalkSpeed (  ) |  | 
| HasEmotionModifier ( [`EmotionModifier`](./../Emotions/EmotionModifier.md) ) |  | 
| HasPersonality ( [`PersonalityType`](./../PersonalityType.md) ) |  | 
| HasSkillLevel ( [`SkillType`](./../Skills/SkillType.md), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32) ) |  | 
| Intersects ( [`RectangleF`](./Person.md) ) |  | 
| IsCloseForTalking ( [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2) ) |  | 
| LowerEmotion ( [`EmotionType`](./../Emotions/EmotionType.md), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`GameSpeed`](./../GameSpeed.md) ) |  | 
| OccupyActionSpot ( [`Furniture`](./Furniture.md), [`ActionSpot`](./ActionSpot.md), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean), [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`Direction2`](./Person.md)> ) |  | 
| RemoveEmotion ( [`EmotionModifier`](./../Emotions/EmotionModifier.md) ) |  | 
| ResetToStatic ( [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) |  | 
| RestoreNeed ( [`NeedType`](./../NeedType.md), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`GameSpeed`](./../GameSpeed.md) ) |  | 
| SetHeldObject ( [`FurnitureType`](./FurnitureType.md), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)[], [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`Guid`](https://docs.microsoft.com/en-us/dotnet/api/System.Guid)> ) |  | 
| SetHeldObject ( [`Furniture`](./Furniture.md) ) |  | 
| SetJob ( [`JobType`](./../Goals/JobType.md) ) |  | 
| StopEmoting (  ) |  | 
| ToCreatedByString (  ) |  | 
| Update ( [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`TimeSpan`](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan), [`GameSpeed`](./../GameSpeed.md) ) |  | 
| Validate (  ) |  | 
| VisitLot ( [`Lot`](./../World/Lot.md) ) |  | 


## Events

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| OnActionsChanged |  | 
| OnEmotionModifiersChanged |  | 
| OnJobChanged |  | 
| OnNewSkillLearned |  | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| CanWalkHere ( [`Map`](./../World/Map.md), [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point), [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) |  | 


