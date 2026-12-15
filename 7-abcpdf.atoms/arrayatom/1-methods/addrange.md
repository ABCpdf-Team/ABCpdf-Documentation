# AddRange Function

Adds the elements in the supplied array at the end of this array

## Syntax

```csharp
void AddRange(ArrayAtom array)
void AddRange(ICollection<Atom> collection)
```

Types: [ArrayAtom](../index.md)

Throws: Exception.

## Params

| Name | Description |
| --- | --- |
| array | The array whose elements should be added. |
| collection | The collection whose elements shall be added. |

## Notes

Adds the elements in the supplied array at the end of this array.

If the supplied array is null then an exception will be raised.
