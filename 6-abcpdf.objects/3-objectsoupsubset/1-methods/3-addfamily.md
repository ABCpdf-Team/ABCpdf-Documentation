# AddFamily Function

Add a parent object along with all objects it refers to.

## Syntax

```csharp
int AddFamily(IndirectObject parent)
int AddFamily(DictAtom parent)
```

Types: [IndirectObject](../../1-indirectobject/index.md), [DictAtom](../../../7-abcpdf.atoms/dictatom/index.md)

Throws: Exception.

## Params

| Name | Description |
| --- | --- |
| parent | The IndirectObject, or the dictionary atom, to be added. |
| return | The number of objects that were added. |

## Notes

Add a parent object along with all objects it refers to.

If a dictionary is specified there is no parent. In this situation only the objects referred to in the dictionary will be added.

If the parent or dictionary is not part of the soup specified in the [ObjectSoupSubset constructor](1-objectsoupsubset.md) then an exception will be raised.
