#### [Tiny Life](Home 'Home')
### [TinyLife.Mods](TinyLife-Mods 'TinyLife.Mods')
## Events Class
A set of events that can be subscribed to by mods to allow for special handling of certain situations.  
To have more events added to this list if they're required by your mods, please reach out to Ellpeck.  
Note that, for events that use an [EventPhase](EventPhase 'TinyLife.Mods.EventPhase'), the subscriber needs to make sure that the code only runs for one of the phases, and not both, by checking the current phase.  
```csharp
public static class Events
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Events  
### Events
- [MapObjectDraw](Events-MapObjectDraw 'TinyLife.Mods.Events.MapObjectDraw')
- [MapObjectUpdate](Events-MapObjectUpdate 'TinyLife.Mods.Events.MapObjectUpdate')
- [MapUpdate](Events-MapUpdate 'TinyLife.Mods.Events.MapUpdate')
