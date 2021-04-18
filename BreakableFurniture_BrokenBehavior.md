#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife_Objects 'TinyLife.Objects').[BreakableFurniture](BreakableFurniture 'TinyLife.Objects.BreakableFurniture')
## BreakableFurniture.BrokenBehavior Enum
A set of enumeration flags that can be used to determine the behavior that a [BreakableFurniture](BreakableFurniture 'TinyLife.Objects.BreakableFurniture') has when it is broken  
```csharp
public enum BreakableFurniture.BrokenBehavior

```
#### Fields
<a name='TinyLife_Objects_BreakableFurniture_BrokenBehavior_Dripping'></a>
`Dripping` 2  
The furniture should spray water particles upwards  
  
<a name='TinyLife_Objects_BreakableFurniture_BrokenBehavior_ElectricityCrackle'></a>
`ElectricityCrackle` 4  
The furniture should have electricity crackle particles  
  
<a name='TinyLife_Objects_BreakableFurniture_BrokenBehavior_Electrocution'></a>
`Electrocution` 16  
The furniture should be able to electrocute someone, which first gives them the [TinyLife.Emotions.EmotionModifier.RepairFail](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Emotions.EmotionModifier.RepairFail 'TinyLife.Emotions.EmotionModifier.RepairFail') and possibly kills them  
  
<a name='TinyLife_Objects_BreakableFurniture_BrokenBehavior_Puddles'></a>
`Puddles` 1  
The furniture should spawn puddles around it  
  
<a name='TinyLife_Objects_BreakableFurniture_BrokenBehavior_Smoke'></a>
`Smoke` 8  
The furniture should display smoke particles  
  
