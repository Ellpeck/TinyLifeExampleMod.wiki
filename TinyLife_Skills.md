#### [Tiny Life](Home 'Home')
## TinyLife.Skills Namespace

| Classes | |
| :--- | :--- |
| [FoodType](FoodType 'TinyLife.Skills.FoodType') | A food type is a type of dish that can be cooked using [TinyLife.Actions.ActionType.GetIngredientsSingle](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.ActionType.GetIngredientsSingle 'TinyLife.Actions.ActionType.GetIngredientsSingle').<br/>Food types store information such as their name and texture, but also the cooking level that is required to make them.<br/>Food types are registered using [Register(FoodType)](FoodType#TinyLife_Skills_FoodType_Register(TinyLife_Skills_FoodType) 'TinyLife.Skills.FoodType.Register(TinyLife.Skills.FoodType)').<br/> |
| [PaintingType](PaintingType 'TinyLife.Skills.PaintingType') | This class represents a type of [Painting](Painting 'TinyLife.Objects.Painting') that can be created using the [TinyLife.Skills.SkillType.Painting](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Skills.SkillType.Painting 'TinyLife.Skills.SkillType.Painting').<br/>Painting types are registered using [Register(PaintingType)](PaintingType#TinyLife_Skills_PaintingType_Register(TinyLife_Skills_PaintingType) 'TinyLife.Skills.PaintingType.Register(TinyLife.Skills.PaintingType)').<br/> |
| [Skill](Skill 'TinyLife.Skills.Skill') | A skill is an ability that a [Person](Person 'TinyLife.Objects.Person') can have which influences their behavior in some way.<br/>Skill instances are created from their corresponding [SkillType](SkillType 'TinyLife.Skills.SkillType').<br/> |
| [SkillType](SkillType 'TinyLife.Skills.SkillType') | A skill is an ability that a [Person](Person 'TinyLife.Objects.Person') can have which influences their behavior in some way.<br/>The SkillType class contains underlying data for a [Skill](Skill 'TinyLife.Skills.Skill') instance, like its name and maximum level.<br/> |

| Enums | |
| :--- | :--- |
| [Quality](Quality 'TinyLife.Skills.Quality') | An enumeration for qualitites of objects like [TinyLife.Objects.FurnitureType.CustomPainting](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.CustomPainting 'TinyLife.Objects.FurnitureType.CustomPainting').<br/>To receive a random quality based on a person's [Skill](Skill 'TinyLife.Skills.Skill') level, use [GetRandomQuality(Person, Random, bool, bool)](SkillType#TinyLife_Skills_SkillType_GetRandomQuality(TinyLife_Objects_Person_System_Random_bool_bool) 'TinyLife.Skills.SkillType.GetRandomQuality(TinyLife.Objects.Person, System.Random, bool, bool)').<br/> |
| [SkillCategory](SkillCategory 'TinyLife.Skills.SkillCategory') | A flag enumeration that determines the categories that a [SkillType](SkillType 'TinyLife.Skills.SkillType') has<br/> |
