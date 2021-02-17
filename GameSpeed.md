#### [Tiny Life](./Home.md 'Home')
### [TinyLife](./TinyLife.md 'TinyLife')
## GameSpeed Enum
An enumeration of all possible game speeds.  
The value of each value is the amount that the game's speed is multiplied with.  
```csharp
public enum GameSpeed
```
### Fields
<a name='GameSpeed-Paused'></a>
`Paused` 0  
A game speed that represents no actions occuring  
  
<a name='GameSpeed-Regular'></a>
`Regular` 1  
A game speed that represents the regular speed  
  
<a name='GameSpeed-Fast'></a>
`Fast` 2  
A game speed with which things happen at twice the [Regular](#GameSpeed-Regular 'TinyLife.GameSpeed.Regular') speed  
  
<a name='GameSpeed-VeryFast'></a>
`VeryFast` 3  
A game speed with which things happen at three times the [Regular](#GameSpeed-Regular 'TinyLife.GameSpeed.Regular') speed  
  
<a name='GameSpeed-ExtremelyFast'></a>
`ExtremelyFast` 20  
A game speed with which things happen at 20 times the [Regular](#GameSpeed-Regular 'TinyLife.GameSpeed.Regular') speed.  
Note that this option is not selectable and only occurs if every household member is asleep or out of town.  
  
