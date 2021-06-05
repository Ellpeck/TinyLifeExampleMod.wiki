#### [Tiny Life](Home 'Home')
## TinyLife.Objects Namespace
### Classes

***
[AbstractSpot](AbstractSpot 'TinyLife.Objects.AbstractSpot')

An [AbstractSpot](AbstractSpot 'TinyLife.Objects.AbstractSpot') is a base class for [ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot') and [ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot').  

***
[ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot')

An action spot is a [AbstractSpot](AbstractSpot 'TinyLife.Objects.AbstractSpot') extension that is used by [Furniture](Furniture 'TinyLife.Objects.Furniture') to declare a location that a [Person](Person 'TinyLife.Objects.Person') can interact with the furniture at  

***
[BreakableFurniture](BreakableFurniture 'TinyLife.Objects.BreakableFurniture')

Breakable furniture is [Furniture](Furniture 'TinyLife.Objects.Furniture') that can be [Broken](BreakableFurniture#TinyLife_Objects_BreakableFurniture_Broken 'TinyLife.Objects.BreakableFurniture.Broken') and then repaired.  
An object of this class is automatically returned in [Construct(int[], Map, Vector2, Nullable&lt;Guid&gt;)](FurnitureType#TinyLife_Objects_FurnitureType_Construct(int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_System_Nullable_System_Guid_) 'TinyLife.Objects.FurnitureType.Construct(int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;System.Guid&gt;)') if no [ConstructedType](FurnitureType_TypeSettings#TinyLife_Objects_FurnitureType_TypeSettings_ConstructedType 'TinyLife.Objects.FurnitureType.TypeSettings.ConstructedType') is set.  

***
[Car](Car 'TinyLife.Objects.Car')

An instance of this class represents an object that can be, or is, part of a [Map](MapObject#TinyLife_Objects_MapObject_Map 'TinyLife.Objects.MapObject.Map').  
If this object's [Position](MapObject#TinyLife_Objects_MapObject_Position 'TinyLife.Objects.MapObject.Position') is set to -1, -1, that is usually an indicator that the object is currently not in the world.  

***
[Clothes](Clothes 'TinyLife.Objects.Clothes')

A set of information and a registry for clothing items (and hair) that a [Person](Person 'TinyLife.Objects.Person') can wear.  
Custom clothes can be registered using [Register(Clothes)](Clothes#TinyLife_Objects_Clothes_Register(TinyLife_Objects_Clothes) 'TinyLife.Objects.Clothes.Register(TinyLife.Objects.Clothes)').  

***
[CornerFurniture](CornerFurniture 'TinyLife.Objects.CornerFurniture')

Corner furniture is furniture like [TinyLife.Objects.FurnitureType.SimpleCounter](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.SimpleCounter 'TinyLife.Objects.FurnitureType.SimpleCounter') and [TinyLife.Objects.FurnitureType.Hedge](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.Hedge 'TinyLife.Objects.FurnitureType.Hedge') that automatically connect to their neighbors  

***
[CornerFurniture.Counter](CornerFurniture_Counter 'TinyLife.Objects.CornerFurniture.Counter')

A counter is a [CornerFurniture](CornerFurniture 'TinyLife.Objects.CornerFurniture') that can also connect to objects that have the [Stove](ObjectCategory#TinyLife_Objects_ObjectCategory_Stove 'TinyLife.Objects.ObjectCategory.Stove') category  

***
[Fence](Fence 'TinyLife.Objects.Fence')

A fence is a furniture used by things like [TinyLife.Objects.FurnitureType.CountryFence](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.CountryFence 'TinyLife.Objects.FurnitureType.CountryFence') that auto-connects similarly to [CornerFurniture](CornerFurniture 'TinyLife.Objects.CornerFurniture'), but by actually adding additional connection textures onto the regular object textures  

***
[Food](Food 'TinyLife.Objects.Food')

A furniture is an instance of a [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType') which is placed in the world, or in a [Person](Person 'TinyLife.Objects.Person')'s hand.  
To register a custom furniture, use [Register(TypeSettings)](FurnitureType#TinyLife_Objects_FurnitureType_Register(TinyLife_Objects_FurnitureType_TypeSettings) 'TinyLife.Objects.FurnitureType.Register(TinyLife.Objects.FurnitureType.TypeSettings)').  

***
[FoodTypedItem](FoodTypedItem 'TinyLife.Objects.FoodTypedItem')

A furniture is an instance of a [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType') which is placed in the world, or in a [Person](Person 'TinyLife.Objects.Person')'s hand.  
To register a custom furniture, use [Register(TypeSettings)](FurnitureType#TinyLife_Objects_FurnitureType_Register(TinyLife_Objects_FurnitureType_TypeSettings) 'TinyLife.Objects.FurnitureType.Register(TinyLife.Objects.FurnitureType.TypeSettings)').  

***
[Furniture](Furniture 'TinyLife.Objects.Furniture')

A furniture is an instance of a [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType') which is placed in the world, or in a [Person](Person 'TinyLife.Objects.Person')'s hand.  
To register a custom furniture, use [Register(TypeSettings)](FurnitureType#TinyLife_Objects_FurnitureType_Register(TinyLife_Objects_FurnitureType_TypeSettings) 'TinyLife.Objects.FurnitureType.Register(TinyLife.Objects.FurnitureType.TypeSettings)').  

***
[FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')

A furniture type is basically a blueprint for [Furniture](Furniture 'TinyLife.Objects.Furniture') objects.  
Each furniture type can create a furniture instance and the type's data will be transferred to the instance.  
Furniture types are automatically listed in the [FurnitureTool](FurnitureTool 'TinyLife.Tools.FurnitureTool') if registered using [Register(TypeSettings)](FurnitureType#TinyLife_Objects_FurnitureType_Register(TinyLife_Objects_FurnitureType_TypeSettings) 'TinyLife.Objects.FurnitureType.Register(TinyLife.Objects.FurnitureType.TypeSettings)').  

***
[Gravestone](Gravestone 'TinyLife.Objects.Gravestone')

A furniture is an instance of a [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType') which is placed in the world, or in a [Person](Person 'TinyLife.Objects.Person')'s hand.  
To register a custom furniture, use [Register(TypeSettings)](FurnitureType#TinyLife_Objects_FurnitureType_Register(TinyLife_Objects_FurnitureType_TypeSettings) 'TinyLife.Objects.FurnitureType.Register(TinyLife.Objects.FurnitureType.TypeSettings)').  

***
[MapObject](MapObject 'TinyLife.Objects.MapObject')

An instance of this class represents an object that can be, or is, part of a [Map](MapObject#TinyLife_Objects_MapObject_Map 'TinyLife.Objects.MapObject.Map').  
If this object's [Position](MapObject#TinyLife_Objects_MapObject_Position 'TinyLife.Objects.MapObject.Position') is set to -1, -1, that is usually an indicator that the object is currently not in the world.  

***
[ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot')

An object spot is a [AbstractSpot](AbstractSpot 'TinyLife.Objects.AbstractSpot') extension that is used by [Furniture](Furniture 'TinyLife.Objects.Furniture') to declare a location that another [Furniture](Furniture 'TinyLife.Objects.Furniture') object can be slotted into.  
This behavior is used for things like plates on counters, flower pots on bedside tables etc.  

***
[Painting](Painting 'TinyLife.Objects.Painting')

A furniture is an instance of a [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType') which is placed in the world, or in a [Person](Person 'TinyLife.Objects.Person')'s hand.  
To register a custom furniture, use [Register(TypeSettings)](FurnitureType#TinyLife_Objects_FurnitureType_Register(TinyLife_Objects_FurnitureType_TypeSettings) 'TinyLife.Objects.FurnitureType.Register(TinyLife.Objects.FurnitureType.TypeSettings)').  

***
[Particle](Particle 'TinyLife.Objects.Particle')

A particle is a [MLEM.Animations.SpriteAnimation](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Animations.SpriteAnimation 'MLEM.Animations.SpriteAnimation') that can be moved and displayed in world space.  
A particle is simply a [MapObject](MapObject 'TinyLife.Objects.MapObject') that does not collide or interact directly with the world, but has all of the same properties.  
A new particle can be added for display using [Spawn(Particle)](Particle#TinyLife_Objects_Particle_Spawn(TinyLife_Objects_Particle) 'TinyLife.Objects.Particle.Spawn(TinyLife.Objects.Particle)').  

***
[Person](Person 'TinyLife.Objects.Person')

A person is a [MapObject](MapObject 'TinyLife.Objects.MapObject') placed on a [Map](Map 'TinyLife.World.Map') that represents a person.  
It stores its actions, clothes, data and movement.  

***
[PersonAi](PersonAi 'TinyLife.Objects.PersonAi')

This class holds the artificial intelligence implementation for a [Person](Person 'TinyLife.Objects.Person').  
The AI automatically selects actions based on their [AiSettings](ActionType_AiSettings 'TinyLife.Actions.ActionType.AiSettings').  

***
[ScreenObject](ScreenObject 'TinyLife.Objects.ScreenObject')

A furniture is an instance of a [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType') which is placed in the world, or in a [Person](Person 'TinyLife.Objects.Person')'s hand.  
To register a custom furniture, use [Register(TypeSettings)](FurnitureType#TinyLife_Objects_FurnitureType_Register(TinyLife_Objects_FurnitureType_TypeSettings) 'TinyLife.Objects.FurnitureType.Register(TinyLife.Objects.FurnitureType.TypeSettings)').  

***
[WornClothes](WornClothes 'TinyLife.Objects.WornClothes')

WornClothes is a wrapper around [Clothes](Clothes 'TinyLife.Objects.Clothes') that additionally stores the colors and whether or not the clothes are from the [ClothesStorage](Household#TinyLife_World_Household_ClothesStorage 'TinyLife.World.Household.ClothesStorage') or not  
### Structs

***
[FurnitureType.TypeSettings](FurnitureType_TypeSettings 'TinyLife.Objects.FurnitureType.TypeSettings')

A set of settings that define the properties of a [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')
### Interfaces

***
[IUpdatingObject](IUpdatingObject 'TinyLife.Objects.IUpdatingObject')

This is an interface that can be added to [MapObject](MapObject 'TinyLife.Objects.MapObject') classes to make them automatically update each update frame.  
This is used by things like [Person](Person 'TinyLife.Objects.Person'), which needs to update for movement etc.  
### Enums

***
[BreakableFurniture.BrokenBehavior](BreakableFurniture_BrokenBehavior 'TinyLife.Objects.BreakableFurniture.BrokenBehavior')

A set of enumeration flags that can be used to determine the behavior that a [BreakableFurniture](BreakableFurniture 'TinyLife.Objects.BreakableFurniture') has when it is broken  

***
[ClothesLayer](ClothesLayer 'TinyLife.Objects.ClothesLayer')

A flag enumeration that defines a set of layers that a [Person](Person 'TinyLife.Objects.Person')'s [Clothes](Clothes 'TinyLife.Objects.Clothes') are rendered with.  
The ordering is based on the order that these should be drawn in.  

***
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')

An object category is a way to tell the [Action](Action 'TinyLife.Actions.Action') and [AbstractSpot](AbstractSpot 'TinyLife.Objects.AbstractSpot') system what type an object is.  
An object can have any number of categories attached to it, since this is a [System.FlagsAttribute](https://docs.microsoft.com/en-us/dotnet/api/System.FlagsAttribute 'System.FlagsAttribute') enumeration.  
Custom modded categories can be added and retrieved using [GetModCategory(string)](MapObject#TinyLife_Objects_MapObject_GetModCategory(string) 'TinyLife.Objects.MapObject.GetModCategory(string)').  

***
[Person.DeathReason](Person_DeathReason 'TinyLife.Objects.Person.DeathReason')

An enum that represents a set of possible reasons for a [Person](Person 'TinyLife.Objects.Person')'s death  

***
[Person.Pose](Person_Pose 'TinyLife.Objects.Person.Pose')

An enumeration that represents a set of poses that a [Person](Person 'TinyLife.Objects.Person') can display  

***
[Visibility](Visibility 'TinyLife.Objects.Visibility')

An enumeration that represents visibility settings for [MapObject](MapObject 'TinyLife.Objects.MapObject') objects  
### Delegates

***
[Person.EfficiencyModifierDelegate(SkillType, float, float)](Person_EfficiencyModifierDelegate(SkillType_float_float) 'TinyLife.Objects.Person.EfficiencyModifierDelegate(TinyLife.Skills.SkillType, float, float)')

A delegate used for [OnGetEfficiencyModifier](Person#TinyLife_Objects_Person_OnGetEfficiencyModifier 'TinyLife.Objects.Person.OnGetEfficiencyModifier')

***
[Person.PassiveActionPriorityDelegate(ActionType, float)](Person_PassiveActionPriorityDelegate(ActionType_float) 'TinyLife.Objects.Person.PassiveActionPriorityDelegate(TinyLife.Actions.ActionType, float)')

A delegate used for [OnGetPassiveActionPriority](Person#TinyLife_Objects_Person_OnGetPassiveActionPriority 'TinyLife.Objects.Person.OnGetPassiveActionPriority')

***
[Person.WalkSpeedDelegate(float)](Person_WalkSpeedDelegate(float) 'TinyLife.Objects.Person.WalkSpeedDelegate(float)')

A delegate used for [OnGetWalkSpeed](Person#TinyLife_Objects_Person_OnGetWalkSpeed 'TinyLife.Objects.Person.OnGetWalkSpeed')
