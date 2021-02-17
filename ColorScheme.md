#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Utilities](./TinyLife-Utilities.md 'TinyLife.Utilities')
## ColorScheme Class
A color scheme is a list of [Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color') instances with which an object can be colored.  
By default, a set of color schemes exist (defined in this class), but new ones can be created easily using [Create(object[])](./ColorScheme-Create(object--).md 'TinyLife.Utilities.ColorScheme.Create(object[])').  
```csharp
public class ColorScheme :
IReadOnlyCollection<Color>,
IEnumerable<Color>,
IEnumerable
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; ColorScheme  

Implements [System.Collections.Generic.IReadOnlyCollection&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IReadOnlyCollection-1 'System.Collections.Generic.IReadOnlyCollection`1')[Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IReadOnlyCollection-1 'System.Collections.Generic.IReadOnlyCollection`1'), [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1'), [System.Collections.IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.IEnumerable 'System.Collections.IEnumerable')  
### Properties
- [Count](./ColorScheme-Count.md 'TinyLife.Utilities.ColorScheme.Count')
- [this[int]](./ColorScheme-this-int-.md 'TinyLife.Utilities.ColorScheme.this[int]')
### Methods
- [Create(object[])](./ColorScheme-Create(object--).md 'TinyLife.Utilities.ColorScheme.Create(object[])')
- [GetEnumerator()](./ColorScheme-GetEnumerator().md 'TinyLife.Utilities.ColorScheme.GetEnumerator()')
- [Load(MLEM.Textures.TextureRegion)](./ColorScheme-Load(TextureRegion).md 'TinyLife.Utilities.ColorScheme.Load(MLEM.Textures.TextureRegion)')
