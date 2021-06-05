#### [Tiny Life](Home 'Home')
## TinyLife.World Namespace
### Classes

***
[BillsMail](BillsMail 'TinyLife.World.BillsMail')

A [Mail](Mail 'TinyLife.World.Mail') type that represents bills for a [Household](Household 'TinyLife.World.Household') to pay  

***
[Door](Door 'TinyLife.World.Door')

An opening is some sort of extrusion in a [Wall](Wall 'TinyLife.World.Wall'), like a window or a door.  
Openings are created from their underlying [OpeningType](OpeningType 'TinyLife.World.OpeningType').  

***
[ExportedHousehold](ExportedHousehold 'TinyLife.World.ExportedHousehold')

This class represents an exported version of a [Household](Household 'TinyLife.World.Household'), storing all of the [Map](Map 'TinyLife.World.Map')-independent data.  

***
[ExportedLot](ExportedLot 'TinyLife.World.ExportedLot')

An exported lot is all of the relevant data of a [Lot](Lot 'TinyLife.World.Lot') that should be exported to a file when clicking the "Export" button in the build menu.  
To create an exported lot from a lot, use [Export()](Lot#TinyLife_World_Lot_Export() 'TinyLife.World.Lot.Export()').  

***
[Household](Household 'TinyLife.World.Household')

A household is a set of [Person](Person 'TinyLife.Objects.Person') instances that live together on the same [Lot](Household#TinyLife_World_Household_Lot 'TinyLife.World.Household.Lot')

***
[Lot](Lot 'TinyLife.World.Lot')

A lot is a designated area in the world (created using the [LotTool](LotTool 'TinyLife.Tools.LotTool')).  
In the way it works, it acts similarly to a small [Map](Map 'TinyLife.World.Map'), allowing the retrieval of various object types only in its designated area.  
A lot has a [LotType](LotType 'TinyLife.World.LotType'), which determines what things can be done on the lot.  

***
[LotEmployment](LotEmployment 'TinyLife.World.LotEmployment')

A lot employment is a job that a [Person](Person 'TinyLife.Objects.Person') executes somewhat perpetually.   
A person with a [LotEmployment](Person#TinyLife_Objects_Person_LotEmployment 'TinyLife.Objects.Person.LotEmployment') does not live on a [Lot](Lot 'TinyLife.World.Lot') or in a [Household](Household 'TinyLife.World.Household'), but instead either works at their lot employment or "leaves the city" through an [TinyLife.Actions.BeAwayFromLotEmploymentAction](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.BeAwayFromLotEmploymentAction 'TinyLife.Actions.BeAwayFromLotEmploymentAction').  
Lot employments can be added to lots using [Employments](LotType#TinyLife_World_LotType_Employments 'TinyLife.World.LotType.Employments') or to a map using [MapWideEmployments](LotEmployment#TinyLife_World_LotEmployment_MapWideEmployments 'TinyLife.World.LotEmployment.MapWideEmployments').  

***
[LotEmployment.Instance](LotEmployment_Instance 'TinyLife.World.LotEmployment.Instance')

An instance of a [LotEmployment](LotEmployment 'TinyLife.World.LotEmployment').  
This is used by [LotEmployment](Person#TinyLife_Objects_Person_LotEmployment 'TinyLife.Objects.Person.LotEmployment') to store additional info about their employment.  

***
[LotType](LotType 'TinyLife.World.LotType')

A lot type is data for a [Lot](Lot 'TinyLife.World.Lot') that determines the required furniture on the lot as well as whether the lot is residential or not.  
Additionally, custom lot types can define different reasons and interactions for [Person](Person 'TinyLife.Objects.Person') objects to visit lots of the type.  

***
[Mail](Mail 'TinyLife.World.Mail')

A class used for sending and receiving mail.  
To add new mail to be sent to a [Household](Household 'TinyLife.World.Household'), use [SendMail(Mail)](Map#TinyLife_World_Map_SendMail(TinyLife_World_Mail) 'TinyLife.World.Map.SendMail(TinyLife.World.Mail)').  

***
[Map](Map 'TinyLife.World.Map')

A map holds all of the data about a city, like its tiles, its objects and its roads.  
A map is split into [MapSection](MapSection 'TinyLife.World.MapSection') objects which allows faster retrieval of objects in an area.  

***
[MapSection](MapSection 'TinyLife.World.MapSection')

A map section is a small area in a [TinyLife.World.MapSection.Map](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.World.MapSection.Map 'TinyLife.World.MapSection.Map') that actually contains the area's objects.  
A map section is always [Size](MapSection#TinyLife_World_MapSection_Size 'TinyLife.World.MapSection.Size')x[Size](MapSection#TinyLife_World_MapSection_Size 'TinyLife.World.MapSection.Size') tiles large.  

***
[Opening](Opening 'TinyLife.World.Opening')

An opening is some sort of extrusion in a [Wall](Wall 'TinyLife.World.Wall'), like a window or a door.  
Openings are created from their underlying [OpeningType](OpeningType 'TinyLife.World.OpeningType').  

***
[OpeningType](OpeningType 'TinyLife.World.OpeningType')

An opening is some sort of extrusion in a [Wall](Wall 'TinyLife.World.Wall'), like a window or a door.  
An opening type stores data that can be used to construct a [Opening](Opening 'TinyLife.World.Opening') instance.  

***
[Roof](Roof 'TinyLife.World.Roof')

A roof is an object on a [Map](Map 'TinyLife.World.Map') that is on a higher level and cannot be interacted with by people  

***
[Room](Room 'TinyLife.World.Room')

A room is an area on a [Map](Room#TinyLife_World_Room_Map 'TinyLife.World.Room.Map') that is surrounded by [Wall](Wall 'TinyLife.World.Wall') objects  

***
[SwingingDoor](SwingingDoor 'TinyLife.World.SwingingDoor')

An opening is some sort of extrusion in a [Wall](Wall 'TinyLife.World.Wall'), like a window or a door.  
Openings are created from their underlying [OpeningType](OpeningType 'TinyLife.World.OpeningType').  

***
[Tile](Tile 'TinyLife.World.Tile')

A tile is an object on a [Map](Map 'TinyLife.World.Map') that represents the covering of the ground (or the ground itself)  

***
[Wall](Wall 'TinyLife.World.Wall')

A wall is an element of a [Map](Map 'TinyLife.World.Map') that stops traversal and that has a [Wallpaper](Wallpaper 'TinyLife.World.Wallpaper') and optionally an [Opening](Wall#TinyLife_World_Wall_Opening 'TinyLife.World.Wall.Opening') attached to it.  

***
[Wallpaper](Wallpaper 'TinyLife.World.Wallpaper')

A wallpaper is a single-instanced object that can be attached to a [Wall](Wall 'TinyLife.World.Wall'), which makes the wall render a different texture.  
To register custom wallpapers, use [Register(string, int, UniformTextureAtlas, Point, TextureRegion, ColorScheme[])](Wallpaper#TinyLife_World_Wallpaper_Register(string_int_MLEM_Textures_UniformTextureAtlas_Microsoft_Xna_Framework_Point_MLEM_Textures_TextureRegion_TinyLife_Utilities_ColorScheme__) 'TinyLife.World.Wallpaper.Register(string, int, MLEM.Textures.UniformTextureAtlas, Microsoft.Xna.Framework.Point, MLEM.Textures.TextureRegion, TinyLife.Utilities.ColorScheme[])'). Note that registered wallpapers need to use a texture generated by [ApplyWallpaperMasks(Texture2D, int, int, Action&lt;UniformTextureAtlas&gt;)](TextureHandler#TinyLife_Utilities_TextureHandler_ApplyWallpaperMasks(Microsoft_Xna_Framework_Graphics_Texture2D_int_int_System_Action_MLEM_Textures_UniformTextureAtlas_) 'TinyLife.Utilities.TextureHandler.ApplyWallpaperMasks(Microsoft.Xna.Framework.Graphics.Texture2D, int, int, System.Action&lt;MLEM.Textures.UniformTextureAtlas&gt;)').  
### Interfaces

***
[IPricedObject](IPricedObject 'TinyLife.World.IPricedObject')

A priced object is an object that has a floating point price value attached to it.  
In the world of Tiny Life, prices are written as "tiny bucks", but they don't necessarily resemble the prices of the American dollar.  
### Enums

***
[LockType](LockType 'TinyLife.World.LockType')

A flags enumeration that determines which groups of people a [SwingingDoor](SwingingDoor 'TinyLife.World.SwingingDoor') is locked for.  
Use [IsLockedFor(LockType, Person, Lot)](Extensions#TinyLife_Utilities_Extensions_IsLockedFor(TinyLife_World_LockType_TinyLife_Objects_Person_TinyLife_World_Lot) 'TinyLife.Utilities.Extensions.IsLockedFor(TinyLife.World.LockType, TinyLife.Objects.Person, TinyLife.World.Lot)') to determine whether a combined lock type flag is locked for a given person.  

***
[RoofType](RoofType 'TinyLife.World.RoofType')

An enumeration that represents the various types that a [Roof](Roof 'TinyLife.World.Roof') can have  

***
[WallMode](WallMode 'TinyLife.World.WallMode')

This enumeration defines the possible rendering types for [Wallpaper](Wallpaper 'TinyLife.World.Wallpaper').  
By default, [Full](WallMode#TinyLife_World_WallMode_Full 'TinyLife.World.WallMode.Full') is rendered, but an [Opening](Opening 'TinyLife.World.Opening') can change the type to allow for windows, doors etc.  
### Delegates

***
[DrawDelegate(GameTime, SpriteBatch, Vector2, Nullable&lt;Color&gt;)](DrawDelegate(GameTime_SpriteBatch_Vector2_Nullable_Color_) 'TinyLife.World.DrawDelegate(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;)')

A delegate used by events that are invoked when something is drawn.  
This event has no [EventPhase](EventPhase 'TinyLife.Mods.EventPhase') attached to it, since drawing is done in a sorted fashion anyway.  

***
[UpdateDelegate(GameTime, TimeSpan, GameSpeed, EventPhase)](UpdateDelegate(GameTime_TimeSpan_GameSpeed_EventPhase) 'TinyLife.World.UpdateDelegate(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, TinyLife.Mods.EventPhase)')

A delegate used by events that are invoked when something is updated  
