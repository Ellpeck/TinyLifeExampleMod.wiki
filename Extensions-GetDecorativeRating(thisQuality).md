#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Utilities](./TinyLife-Utilities.md 'TinyLife.Utilities').[Extensions](./Extensions.md 'TinyLife.Utilities.Extensions')
## Extensions.GetDecorativeRating(TinyLife.Skills.Quality) Method
Returns the decorative rating of an object with the given [Quality](./Quality.md 'TinyLife.Skills.Quality').  
The returned values are as follows:  
[Terrible](./Quality.md#Quality-Terrible 'TinyLife.Skills.Quality.Terrible'): -2,  
[Good](./Quality.md#Quality-Good 'TinyLife.Skills.Quality.Good'): 1,  
[Great](./Quality.md#Quality-Great 'TinyLife.Skills.Quality.Great'): 1,  
[Perfect](./Quality.md#Quality-Perfect 'TinyLife.Skills.Quality.Perfect'): 2,  
[Masterpiece](./Quality.md#Quality-Masterpiece 'TinyLife.Skills.Quality.Masterpiece'): 3,  
Else: 0.  
```csharp
public static int GetDecorativeRating(this TinyLife.Skills.Quality quality);
```
#### Parameters
<a name='TinyLife-Utilities-Extensions-GetDecorativeRating(TinyLife-Skills-Quality)-quality'></a>
`quality` [Quality](./Quality.md 'TinyLife.Skills.Quality')  
  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
