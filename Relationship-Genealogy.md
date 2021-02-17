#### [Tiny Life](./Home.md 'Home')
### [TinyLife](./TinyLife.md 'TinyLife').[Relationship](./Relationship.md 'TinyLife.Relationship')
## Relationship.Genealogy Field
The [GenealogyType](./GenealogyType.md 'TinyLife.GenealogyType') of this relationship.  
Note that the genealogy's value works in the following direction: "I am the [Genealogy] of [OtherPerson]".  
Note that [OtherPerson](./Relationship-OtherPerson.md 'TinyLife.Relationship.OtherPerson') will always have the [GenealogyType](./GenealogyType.md 'TinyLife.GenealogyType')'s [GetOpposite(TinyLife.GenealogyType)](./Extensions-GetOpposite(thisGenealogyType).md 'TinyLife.Utilities.Extensions.GetOpposite(TinyLife.GenealogyType)').  
```csharp
public GenealogyType Genealogy;
```
#### Field Value
[GenealogyType](./GenealogyType.md 'TinyLife.GenealogyType')  
