#### [Tiny Life](Home 'Home')
### [TinyLife](TinyLife 'TinyLife')
## GenealogyType Enum
An enumeration that represents the type that a [Relationship](Relationship 'TinyLife.Relationship')'s genealogy can have.  
Note that these typs are deliberately gender-neutral.  
```csharp
public enum GenealogyType

```
#### Fields
<a name='TinyLife_GenealogyType_Child'></a>
`Child` 2  
A genealogy type that represents a child of a [Parent](GenealogyType#TinyLife_GenealogyType_Parent 'TinyLife.GenealogyType.Parent')
  
<a name='TinyLife_GenealogyType_Grandchild'></a>
`Grandchild` 7  
A genealogy type that represents a grandchild of a [Grandparent](GenealogyType#TinyLife_GenealogyType_Grandparent 'TinyLife.GenealogyType.Grandparent')
  
<a name='TinyLife_GenealogyType_Grandparent'></a>
`Grandparent` 6  
A genealogy type that represents a grandparent of a [Grandchild](GenealogyType#TinyLife_GenealogyType_Grandchild 'TinyLife.GenealogyType.Grandchild')
  
<a name='TinyLife_GenealogyType_Nibling'></a>
`Nibling` 4  
A genealogy type that represents a nibling (niece or nephew) of a [Pibling](GenealogyType#TinyLife_GenealogyType_Pibling 'TinyLife.GenealogyType.Pibling')
  
<a name='TinyLife_GenealogyType_Parent'></a>
`Parent` 1  
A genealogy type that represents a parent of a [Child](GenealogyType#TinyLife_GenealogyType_Child 'TinyLife.GenealogyType.Child')
  
<a name='TinyLife_GenealogyType_Pibling'></a>
`Pibling` 5  
A genealogy type that represents a pibling (aunt or uncle) or a [Nibling](GenealogyType#TinyLife_GenealogyType_Nibling 'TinyLife.GenealogyType.Nibling')
  
<a name='TinyLife_GenealogyType_Sibling'></a>
`Sibling` 3  
A genealogy type that represents a sibling  
  
<a name='TinyLife_GenealogyType_Unrelated'></a>
`Unrelated` 0  
A genealogy type that represents two unrelated people  
  
