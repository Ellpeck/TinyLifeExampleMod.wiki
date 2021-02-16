# [TinyLifeApi](./Home.md)

## Namespaces

### TinyLife

- [`GameImpl`](./TinyLife/GameImpl.md)
	- The main class for Tiny Life, which houses a set of important game-wide properties.
- [`Localization`](./TinyLife/Localization.md)
	- A class that houses the currently loaded language as well as allows for switching the currently selected language
- [`Need`](./TinyLife/Need.md)
	- A need is a desire that a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) can have to a given extent, defined by [Value](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Need.md).  Each need is instantiated through its associated [NeedType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/NeedType.md).
- [`NeedType`](./TinyLife/NeedType.md)
	- A need is a desire that a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) can have to a given extent.  To register a custom need type, use [NeedType)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/NeedType/Register(TinyLife/NeedType).md).
- [`Options`](./TinyLife/Options.md)
	- The game's options, which are displayed in the [Boolean)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Uis/Menus/InitializeOptions(MLEM/Ui/UiSystem,System/Boolean,System/Boolean).md) menu and saved to disk
- [`PerSaveOptions`](./TinyLife/PerSaveOptions.md)
	- The game's per-save options, which are displayed in the [Boolean)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Uis/Menus/InitializeOptions(MLEM/Ui/UiSystem,System/Boolean,System/Boolean).md) menu and saved to disk.  Note that [Instance](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/PerSaveOptions.md) is null if there is no [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameImpl.md) loaded.
- [`PersonalityType`](./TinyLife/PersonalityType.md)
	- A personality type is a trait that a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) can have.  Each personality type is meant to influence the person's behavior and abilities slightly in a certain way.
- [`Relationship`](./TinyLife/Relationship.md)
	- A relationship is a connection between two [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) objects.  It should be noted that a relationship is not always the same between a person and the linked [OtherPerson](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Relationship.md).  What this means is that A can have a good relationship to B, but B can have a less good relationship to A.
### World

- [`Door`](./TinyLife/World/Door.md)
- [`ExportedHousehold`](./TinyLife/World/ExportedHousehold.md)
	- This class represents an exported version of a [Household](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Household.md), storing all of the [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Map.md)-independent data.
- [`ExportedLot`](./TinyLife/World/ExportedLot.md)
	- An exported lot is all of the relevant data of a [Lot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Lot.md) that should be exported to a file when clicking the "Export" button in the build menu.  To create an exported lot from a lot, use [Export](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Lot/Export.md).
- [`Household`](./TinyLife/World/Household.md)
	- A household is a set of [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) instances that live together on the same [Lot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Household.md)
- [`IPricedObject`](./TinyLife/World/IPricedObject.md)
	- A priced object is an object that has a floating point price value attached to it.  In the world of Tiny Life, prices are written as "tiny bucks", but they don't necessarily resemble the prices of the American dollar.
- [`Lot`](./TinyLife/World/Lot.md)
	- A lot is a designated area in the world (created using the [LotTool](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/LotTool.md)).  In the way it works, it acts similarly to a small [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Map.md), allowing the retrieval of various object types only in its designated area.  A lot has a [LotType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/LotType.md), which determines what things can be done on the lot.
- [`LotType`](./TinyLife/World/LotType.md)
	- A lot type is data for a [Lot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Lot.md) that determines the required furniture on the lot as well as whether the lot is residential or not.  Additionally, custom lot types can define different reasons and interactions for [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) objects to visit lots of the type.
- [`Map`](./TinyLife/World/Map.md)
	- A map holds all of the data about a city, like its tiles, its objects and its roads.  A map is split into [MapSection](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/MapSection.md) objects which allows faster retrieval of objects in an area.
- [`MapSection`](./TinyLife/World/MapSection.md)
	- A map section is a small area in a [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/MapSection.md) that actually contains the area's objects.  A map section is always [Size](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/MapSection.md)x[Size](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/MapSection.md) tiles large.
- [`Opening`](./TinyLife/World/Opening.md)
	- An opening is some sort of extrusion in a [Wall](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall.md), like a window or a door.  Openings are created from their underlying [OpeningType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/OpeningType.md).
- [`OpeningType`](./TinyLife/World/OpeningType.md)
	- An opening is some sort of extrusion in a [Wall](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall.md), like a window or a door.  An opening type stores data that can be used to construct a [Opening](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Opening.md) instance.
- [`Roof`](./TinyLife/World/Roof.md)
	- A roof is an object on a [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Map.md) that is on a higher level and cannot be interacted with by people
- [`Room`](./TinyLife/World/Room.md)
	- A room is an area on a [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Room.md) that is surrounded by [Wall](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall.md) objects
- [`Tile`](./TinyLife/World/Tile.md)
	- A tile is an object on a [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Map.md) that represents the covering of the ground (or the ground itself)
- [`Wall`](./TinyLife/World/Wall.md)
	- A wall is an element of a [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Map.md) that stops traversal and that has a [Wallpaper](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wallpaper.md) and optionally an [Opening](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall.md) attached to it.
- [`Wallpaper`](./TinyLife/World/Wallpaper.md)
	- A wallpaper is a single-instanced object that can be attached to a [Wall](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall.md), which makes the wall render a different texture.  To register custom wallpapers, use [TextureRegion)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wallpaper/Register(System/String,System/Int32,MLEM/Textures/UniformTextureAtlas,Microsoft/Xna/Framework/Point,TinyLife/Utilities/ColorScheme,MLEM/Textures/TextureRegion).md). Note that registered wallpapers need to use a texture generated by [UniformTextureAtlas})](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Utilities/TextureHandler/ApplyWallpaperMasks(Microsoft/Xna/Framework/Graphics/Texture2D,System/Int32,System/Int32,System/Action{MLEM/Textures/UniformTextureAtlas}).md).
### Utilities

- [`ColorScheme`](./TinyLife/Utilities/ColorScheme.md)
	- A color scheme is a list of [Color](https://github.com/hargitomi97/sigstat/blob/master/docs/md/Microsoft/Xna/Framework/Color.md) instances with which an object can be colored.  By default, a set of color schemes exist (defined in this class), but new ones can be created easily using [Object](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Utilities/ColorScheme/Create(System/Object.md).
- [`Extensions`](./TinyLife/Utilities/Extensions.md)
	- A set of extensions for dealing with various things required by Tiny Life.
- [`StaticJsonConverter`](./TinyLife/Utilities/StaticJsonConverter-1.md)\<[`T`](./Home.md)>
	- A [JsonConverter-1](https://github.com/hargitomi97/sigstat/blob/master/docs/md/Newtonsoft/Json/JsonConverter-1.md) that doesn't actually serialize the object, but instead serializes the name given to it by the underlying [Dictionary-2](https://github.com/hargitomi97/sigstat/blob/master/docs/md/System/Collections/Generic/Dictionary-2.md).
- [`TextureHandler`](./TinyLife/Utilities/TextureHandler.md)
	- The texture handler stores data for the game's textures, including all of the game's internal textures and various utility methods.  It also stores the game's [RuntimeTexturePacker](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Data/RuntimeTexturePacker.md) which is used to pack all textures into a big texture for performance.
### Uis

- [`CharacterCreator`](./TinyLife/Uis/CharacterCreator.md)
	- The character creator is displayed when a person (or household) is being edited in terms of their [Clothes](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Clothes.md) and [PersonalityType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/PersonalityType.md)s.
- [`Cursor`](./TinyLife/Uis/Cursor.md)
	- The Cursor class contains ways to change the [MouseCursor](https://github.com/hargitomi97/sigstat/blob/master/docs/md/Microsoft/Xna/Framework/Input/MouseCursor.md) visuals to different [CursorType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Uis/CursorType.md) values
- [`Notifications`](./TinyLife/Uis/Notifications.md)
	- This class holds information about the current and past notifications that are displayed in the top center of the screen.  To create custom notifications, use [String)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Uis/Notifications/Add(TinyLife/Objects/MapObject,System/String).md) or [String)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Uis/Notifications/Add(MLEM/Textures/TextureRegion,System/String).md).
### Tools

- [`FurniturePlacer`](./TinyLife/Tools/FurniturePlacer.md)
	- A helper class that represents a tool part which allows the placement and movement of furniture objects.  This class is used by [FurnitureTool](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/FurnitureTool.md) and [MoveTool](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/MoveTool.md).
- [`FurnitureTool`](./TinyLife/Tools/FurnitureTool.md)
- [`LotTool`](./TinyLife/Tools/LotTool.md)
- [`MoveLotTool`](./TinyLife/Tools/MoveLotTool.md)
- [`MoveTool`](./TinyLife/Tools/MoveTool.md)
- [`OpeningTool`](./TinyLife/Tools/OpeningTool.md)
- [`PlayModeTool`](./TinyLife/Tools/PlayModeTool.md)
- [`RemoveTool`](./TinyLife/Tools/RemoveTool.md)
- [`RoofTool`](./TinyLife/Tools/RoofTool.md)
- [`TileTool`](./TinyLife/Tools/TileTool.md)
- [`Tool`](./TinyLife/Tools/Tool.md)
	- A tool is a type of game mode that is currently active.  Tools are split up into the [PlayModeTool](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/Tool.md) and [BuildTools](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/Tool.md), the latter of which holds all tools that can be found in the build menu.
- [`WallpaperTool`](./TinyLife/Tools/WallpaperTool.md)
- [`WallTool`](./TinyLife/Tools/WallTool.md)
### Skills

- [`FoodType`](./TinyLife/Skills/FoodType.md)
	- A food type is a type of dish that can be cooked using [GetIngredients](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType.md).  Food types store information such as their name and texture, but also the cooking level that is required to make them.  Food types are registered using [FoodType)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/FoodType/Register(TinyLife/Skills/FoodType).md).
- [`PaintingType`](./TinyLife/Skills/PaintingType.md)
	- This class represents a type of [Painting](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Painting.md) that can be created using the [Painting](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/SkillType.md).  Painting types are registered using [PaintingType)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/PaintingType/Register(TinyLife/Skills/PaintingType).md).
- [`Skill`](./TinyLife/Skills/Skill.md)
	- A skill is an ability that a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) can have which influences their behavior in some way.  Skill instances are created from their corresponding [SkillType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/SkillType.md).
- [`SkillType`](./TinyLife/Skills/SkillType.md)
	- A skill is an ability that a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) can have which influences their behavior in some way.  The SkillType class contains underlying data for a [Skill](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/Skill.md) instance, like its name and maximum level.
### Objects

- [`AbstractSpot`](./TinyLife/Objects/AbstractSpot.md)
	- An [AbstractSpot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/AbstractSpot.md) is a base class for [ObjectSpot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/ObjectSpot.md) and [ActionSpot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/ActionSpot.md).
- [`ActionSpot`](./TinyLife/Objects/ActionSpot.md)
	- An action spot is a [AbstractSpot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/AbstractSpot.md) extension that is used by [Furniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture.md) to declare a location that a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) can interact with the furniture at
- [`BreakableFurniture`](./TinyLife/Objects/BreakableFurniture.md)
	- Breakable furniture is [Furniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture.md) that can be [Broken](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/BreakableFurniture.md) and then repaired.  An object of this class is automatically returned in [Int32](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType/Construct(System/Int32.md) if no [ConstructedType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType/TypeSettings.md) is set.
- [`Car`](./TinyLife/Objects/Car.md)
- [`Clothes`](./TinyLife/Objects/Clothes.md)
	- A set of information and a registry for clothing items (and hair) that a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) can wear.  Custom clothes can be registered using [Clothes)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Clothes/Register(TinyLife/Objects/Clothes).md).
- [`CornerFurniture`](./TinyLife/Objects/CornerFurniture.md)
	- Corner furniture is furniture like [SimpleCounter](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType.md) and [Hedge](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType.md) that automatically connect to their neighbors
- [`Fence`](./TinyLife/Objects/Fence.md)
	- A fence is a furniture used by things like [CountryFence](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType.md) that auto-connects similarly to [CornerFurniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/CornerFurniture.md), but by actually adding additional connection textures onto the regular object textures
- [`Food`](./TinyLife/Objects/Food.md)
- [`FoodTypedItem`](./TinyLife/Objects/FoodTypedItem.md)
- [`Furniture`](./TinyLife/Objects/Furniture.md)
	- A furniture is an instance of a [FurnitureType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType.md) which is placed in the world, or in a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md)'s hand.  To register a custom furniture, use [TypeSettings)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType/Register(TinyLife/Objects/FurnitureType/TypeSettings).md).
- [`FurnitureType`](./TinyLife/Objects/FurnitureType.md)
	- A furniture type is basically a blueprint for [Furniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture.md) objects.  Each furniture type can create a furniture instance and the type's data will be transferred to the instance.  Furniture types are automatically listed in the [FurnitureTool](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/FurnitureTool.md) if registered using [TypeSettings)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType/Register(TinyLife/Objects/FurnitureType/TypeSettings).md).
- [`Gravestone`](./TinyLife/Objects/Gravestone.md)
- [`IUpdatingObject`](./TinyLife/Objects/IUpdatingObject.md)
	- This is an interface that can be added to [MapObject](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject.md) classes to make them automatically update each update frame.  This is used by things like [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md), which needs to update for movement etc.
- [`MapObject`](./TinyLife/Objects/MapObject.md)
	- An instance of this class represents an object that can be, or is, part of a [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject.md).  If this object's [Position](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject.md) is set to -1, -1, that is usually an indicator that the object is currently not in the world.
- [`ObjectSpot`](./TinyLife/Objects/ObjectSpot.md)
	- An object spot is a [AbstractSpot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/AbstractSpot.md) extension that is used by [Furniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture.md) to declare a location that another [Furniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture.md) object can be slotted into.  This behavior is used for things like plates on counters, flower pots on bedside tables etc.
- [`Painting`](./TinyLife/Objects/Painting.md)
- [`Particle`](./TinyLife/Objects/Particle.md)
	- A particle is a [SpriteAnimation](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Animations/SpriteAnimation.md) that can be moved and displayed in world space.  A particle is simply a [MapObject](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject.md) that does not collide or interact directly with the world, but has all of the same properties.  A new particle can be added for display using [Particle)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Particle/Spawn(TinyLife/Objects/Particle).md).
- [`Person`](./TinyLife/Objects/Person.md)
	- A person is a [MapObject](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject.md) placed on a [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Map.md) that represents a person.  It stores its actions, clothes, data and movement.
- [`PersonAi`](./TinyLife/Objects/PersonAi.md)
	- This class holds the artificial intelligence implementation for a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md).  The AI automatically selects actions based on their [AiSettings](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType/AiSettings.md).
- [`ScreenObject`](./TinyLife/Objects/ScreenObject.md)
- [`WornClothes`](./TinyLife/Objects/WornClothes.md)
	- WornClothes is a wrapper around [Clothes](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Clothes.md) that additionally stores the colors and whether or not the clothes are from the [ClothesStorage](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Household.md) or not
### Mods

- [`Events`](./TinyLife/Mods/Events.md)
	- A set of events that can be subscribed to by mods to allow for special handling of certain situations.  To have more events added to this list if they're required by your mods, please reach out to Ellpeck.  Note that, for events that use an [EventPhase](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Mods/EventPhase.md), the subscriber needs to make sure that the code only runs for one of the phases, and not both, by checking the current phase.
- [`Mod`](./TinyLife/Mods/Mod.md)
	- The base class for all Tiny Life mods.  For an example mod, see <see href="https://github.com/Ellpeck/TinyLifeExampleMod" />.  Mods are uniquely identified by their ID. The id is the name of the class that extends [Mod](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Mods/Mod.md).
- [`ModInfo`](./TinyLife/Mods/ModInfo.md)
	- A mod info is a set of properties that every [Mod](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Mods/ModInfo.md) instance is assigned
- [`ModLoader`](./TinyLife/Mods/ModLoader.md)
	- The mod loader loads [Mod](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Mods/Mod.md) instances from the [GetModsFolder](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Mods/ModLoader/GetModsFolder.md).
### Goals

- [`Job`](./TinyLife/Goals/Job.md)
	- A job is a kind of work that a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Goals/Job.md) can have.  The person's current job is accessible using [Job](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md).  A job instance is constructed from its underlying [JobType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Goals/JobType.md).
- [`JobType`](./TinyLife/Goals/JobType.md)
	- A job type is a singleton containing various kinds of data for a [Job](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Goals/Job.md) instance.  New jobs can be registered using [JobType)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Goals/JobType/Register(TinyLife/Goals/JobType).md).
### Emotions

- [`EmotionModifier`](./TinyLife/Emotions/EmotionModifier.md)
	- An emotion modifier stores information about a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md)'s current or past actions or events that influenced their [Emotion](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) in some way.  Each emotion modifier contributes to the person's emotion, and the emotion modifier with the highest combined [Amount](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Emotions/EmotionModifier/Instance.md) determines the person's [Emotion](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md).  Emotion modifiers can be applied automatically using [Condition](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Emotions/EmotionModifier.md) or manually using [TimeSpan)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person/AddEmotion(TinyLife/Emotions/EmotionModifier,System/Int32,System/TimeSpan).md).
- [`EmotionType`](./TinyLife/Emotions/EmotionType.md)
	- An emotion type is a type of feeling that a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) can have.  The emotion that a person has results from that person's applied [EmotionModifier](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Emotions/EmotionModifier.md)[Instance](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Emotions/EmotionModifier/Instance.md)s.
### Actions

- [`Action`](./TinyLife/Actions/Action.md)
	- An action is something that a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) does.  An action is always derived from an underlying [ActionType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType.md) that contains various action settings.  Actions can be queued up for a person ([ActionQueue](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md)) or currently active ([CurrentActions](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md)).  To create a more complex action, it is best to extend [MultiAction](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/MultiAction.md).
- [`ActionInfo`](./TinyLife/Actions/ActionInfo.md)
	- An action info is a set of information that is required to execute an action
- [`ActionType`](./TinyLife/Actions/ActionType.md)
	- Action types are blueprints for [Action](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action.md) instances which can be registered using [TypeSettings)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType/Register(TinyLife/Actions/ActionType/TypeSettings).md).  An action type contains information about its action and can create an instance using [Construct](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType/TypeSettings.md).
- [`ActionVariety`](./TinyLife/Actions/ActionVariety.md)
	- An action variety is a modification to a [ActionType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType.md) that represents a slightly changed version of the generic action type.  Action varieties are used, for example, by [PrepareFood](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType.md) to determine the kind of food that should be prepared.
- [`ComputerAction`](./TinyLife/Actions/ComputerAction.md)
- [`DriveAction`](./TinyLife/Actions/DriveAction.md)
- [`Emote`](./TinyLife/Actions/Emote.md)
	- An emote is a graphic that can be displayed in a bubble over a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md), usually as part of a conversation.
- [`GetAndSitDownAction`](./TinyLife/Actions/GetAndSitDownAction.md)
- [`GoHereAction`](./TinyLife/Actions/GoHereAction.md)
- [`MultiAction`](./TinyLife/Actions/MultiAction.md)
	- A multi action is an action that can have different actions executed before and/or after itself.  This is quite useful if an action requires a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) to go somewhere to pick up an item etc.
- [`OutOfTownAction`](./TinyLife/Actions/OutOfTownAction.md)
	- An out-of-town action is an action where the [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) finds the closest exit road and then exits the city using that road.  Out-of-town actions are things like going to work, where the destination location isn't visible to the player.
- [`PathfindAction`](./TinyLife/Actions/PathfindAction.md)
	- A pathfinding action is an action that first finds a path and then allows that path to be traversed.  The pathfinding is done using [AStar2](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Pathfinding/AStar2.md).
- [`SellAction`](./TinyLife/Actions/SellAction.md)
- [`SitAction`](./TinyLife/Actions/SitAction.md)
- [`SitAtDeskObjectAction`](./TinyLife/Actions/SitAtDeskObjectAction.md)
- [`SocialAction`](./TinyLife/Actions/SocialAction.md)
	- A social action is an action that involves two [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) instances.  Before a social action "actually" starts, both parties have to have the action as their current action.  For this to happen, the person that initiates the action follows the [Partner](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/SocialAction.md) until they reach them (or give up).
- [`TalkAction`](./TinyLife/Actions/TalkAction.md)
	- TalkAction is a generic social action with a set of pre-defined parameters.  Things like [PersonalityType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/PersonalityType.md) and [Charisma](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/SkillType.md) automatically influence this interaction's [FriendshipGain](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/TalkAction/TalkSettings.md) and [GoBadlyChance](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/TalkAction/TalkSettings.md).  [TalkSettings)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/TalkAction/Create(System/String,System/Func{TinyLife/Objects/Person,System/Int32},TinyLife/Actions/TalkAction/TalkSettings).md) should be used to create a talk action.
- [`TellPeopleToLeaveRoomAction`](./TinyLife/Actions/TellPeopleToLeaveRoomAction.md)
- [`UnderlyingAction`](./TinyLife/Actions/UnderlyingAction.md)
	- An UnderlyingAction is a class that can instantiate a single [Action](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/UnderlyingAction.md) that will be executed as part of the action it is used in.  Note that, when using this class, [GameSpeed)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/UnderlyingAction/Update(Microsoft/Xna/Framework/GameTime,System/TimeSpan,TinyLife/GameSpeed).md) and [Person)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/UnderlyingAction/Validate(TinyLife/Objects/Person).md) have to be called in the appropriate places.
- [`WalkAction`](./TinyLife/Actions/WalkAction.md)

