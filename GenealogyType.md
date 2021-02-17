#### [Tiny Life](./Home.md 'Home')
### [TinyLife](./TinyLife.md 'TinyLife')
## GenealogyType Enum
An enumeration that represents the type that a [Relationship](./Relationship.md 'TinyLife.Relationship')'s genealogy can have.  
Note that these typs are deliberately gender-neutral.  
```csharp
public enum GenealogyType
```
### Fields
<a name='GenealogyType-Unrelated'></a>
`Unrelated` 0  
A genealogy type that represents two unrelated people  
  
<a name='GenealogyType-Parent'></a>
`Parent` 1  
A genealogy type that represents a parent of a [Child](#GenealogyType-Child 'TinyLife.GenealogyType.Child')  
  
<a name='GenealogyType-Child'></a>
`Child` 2  
A genealogy type that represents a child of a [Parent](#GenealogyType-Parent 'TinyLife.GenealogyType.Parent')  
  
<a name='GenealogyType-Sibling'></a>
`Sibling` 3  
A genealogy type that represents a sibling  
  
<a name='GenealogyType-Nibling'></a>
`Nibling` 4  
A genealogy type that represents a nibling (niece or nephew) of a [Pibling](#GenealogyType-Pibling 'TinyLife.GenealogyType.Pibling')  
  
<a name='GenealogyType-Pibling'></a>
`Pibling` 5  
A genealogy type that represents a pibling (aunt or uncle) or a [Nibling](#GenealogyType-Nibling 'TinyLife.GenealogyType.Nibling')  
  
<a name='GenealogyType-Grandparent'></a>
`Grandparent` 6  
A genealogy type that represents a grandparent of a [Grandchild](#GenealogyType-Grandchild 'TinyLife.GenealogyType.Grandchild')  
  
<a name='GenealogyType-Grandchild'></a>
`Grandchild` 7  
A genealogy type that represents a grandchild of a [Grandparent](#GenealogyType-Grandparent 'TinyLife.GenealogyType.Grandparent')  
  
