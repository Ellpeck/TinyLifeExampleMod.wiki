#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World')
## MapSection Class
A map section is a small area in a [TinyLife.World.MapSection.Map](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.World.MapSection.Map 'TinyLife.World.MapSection.Map') that actually contains the area's objects.  
A map section is always [Size](./MapSection-Size.md 'TinyLife.World.MapSection.Size')x[Size](./MapSection-Size.md 'TinyLife.World.MapSection.Size') tiles large.  
```csharp
public class MapSection : GenericDataHolder
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; MapSection  
### Constructors
- [MapSection(TinyLife.World.Map, Microsoft.Xna.Framework.Point)](./MapSection-MapSection(Map_Point).md 'TinyLife.World.MapSection.MapSection(TinyLife.World.Map, Microsoft.Xna.Framework.Point)')
### Fields
- [SectionPos](./MapSection-SectionPos.md 'TinyLife.World.MapSection.SectionPos')
- [Size](./MapSection-Size.md 'TinyLife.World.MapSection.Size')
### Properties
- [Pos](./MapSection-Pos.md 'TinyLife.World.MapSection.Pos')
### Methods
- [RemoveOutdatedRooms()](./MapSection-RemoveOutdatedRooms().md 'TinyLife.World.MapSection.RemoveOutdatedRooms()')
- [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](./MapSection-Update(GameTime_TimeSpan_GameSpeed).md 'TinyLife.World.MapSection.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
- [Validate()](./MapSection-Validate().md 'TinyLife.World.MapSection.Validate()')
