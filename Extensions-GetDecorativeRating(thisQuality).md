#### [Tiny Life](Home 'Home')
### [TinyLife.Utilities](TinyLife-Utilities 'TinyLife.Utilities').[Extensions](Extensions 'TinyLife.Utilities.Extensions')
## Extensions.GetDecorativeRating(TinyLife.Skills.Quality) Method
Returns the decorative rating of an object with the given [Quality](Quality 'TinyLife.Skills.Quality').  
The returned values are as follows:  
[Terrible](Quality#Quality-Terrible 'TinyLife.Skills.Quality.Terrible'): -2,  
[Good](Quality#Quality-Good 'TinyLife.Skills.Quality.Good'): 1,  
[Great](Quality#Quality-Great 'TinyLife.Skills.Quality.Great'): 1,  
[Perfect](Quality#Quality-Perfect 'TinyLife.Skills.Quality.Perfect'): 2,  
[Masterpiece](Quality#Quality-Masterpiece 'TinyLife.Skills.Quality.Masterpiece'): 3,  
Else: 0.  
```csharp
public static int GetDecorativeRating(this TinyLife.Skills.Quality quality);
```
#### Parameters
<a name='TinyLife-Utilities-Extensions-GetDecorativeRating(TinyLife-Skills-Quality)-quality'></a>
`quality` [Quality](Quality 'TinyLife.Skills.Quality')  
  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
