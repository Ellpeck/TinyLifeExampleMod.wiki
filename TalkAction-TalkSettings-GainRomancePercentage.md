#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[TalkAction](TalkAction 'TinyLife.Actions.TalkAction').[TalkAction.TalkSettings](TalkAction-TalkSettings 'TinyLife.Actions.TalkAction.TalkSettings')
## TalkAction.TalkSettings.GainRomancePercentage Field
A function that returns what percentage (between 0 and 1) of [FriendshipGain](TalkAction-TalkSettings-FriendshipGain 'TinyLife.Actions.TalkAction.TalkSettings.FriendshipGain') is added to the relationship as [RomanceLevel](Relationship-RomanceLevel 'TinyLife.Relationship.RomanceLevel') rather than [FriendLevel](Relationship-FriendLevel 'TinyLife.Relationship.FriendLevel').  
If an interaction is romantic in nature, this function should return a value greater than 0.  
If this function is null, 0% of the friendship gain will be romantic.  
```csharp
public Func<ActionInfo,float> GainRomancePercentage;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
