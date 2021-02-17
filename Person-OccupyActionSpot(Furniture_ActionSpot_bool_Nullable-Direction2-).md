#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.OccupyActionSpot(TinyLife.Objects.Furniture, TinyLife.Objects.ActionSpot, bool, System.Nullable&lt;MLEM.Misc.Direction2&gt;) Method
Causes the given action spot of the given furniture to be marked as occupied.  
Optionally, the [VisualPosition](./Person-VisualPosition.md 'TinyLife.Objects.Person.VisualPosition') can also be changed, causing this person to look as if they were sitting, standing or laying on the furniture.  
Note that the values set in this method are reset every [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](./Person-Update(GameTime_TimeSpan_GameSpeed).md 'TinyLife.Objects.Person.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') call.  
```csharp
public void OccupyActionSpot(TinyLife.Objects.Furniture furniture, TinyLife.Objects.ActionSpot spot, bool enterSpot, System.Nullable<MLEM.Misc.Direction2> rotation=null);
```
#### Parameters
<a name='TinyLife-Objects-Person-OccupyActionSpot(TinyLife-Objects-Furniture_TinyLife-Objects-ActionSpot_bool_System-Nullable-MLEM-Misc-Direction2-)-furniture'></a>
`furniture` [Furniture](./Furniture.md 'TinyLife.Objects.Furniture')  
The furniture to occupy  
  
<a name='TinyLife-Objects-Person-OccupyActionSpot(TinyLife-Objects-Furniture_TinyLife-Objects-ActionSpot_bool_System-Nullable-MLEM-Misc-Direction2-)-spot'></a>
`spot` [ActionSpot](./ActionSpot.md 'TinyLife.Objects.ActionSpot')  
The action spot to occupy on the furniture  
  
<a name='TinyLife-Objects-Person-OccupyActionSpot(TinyLife-Objects-Furniture_TinyLife-Objects-ActionSpot_bool_System-Nullable-MLEM-Misc-Direction2-)-enterSpot'></a>
`enterSpot` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the visual position should be updated to enter the spot  
  
<a name='TinyLife-Objects-Person-OccupyActionSpot(TinyLife-Objects-Furniture_TinyLife-Objects-ActionSpot_bool_System-Nullable-MLEM-Misc-Direction2-)-rotation'></a>
`rotation` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The rotation that this person should get, or null to use the spot's default rotation  
  
