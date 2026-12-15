# CopyTo Function

Copies the Atoms into an array.

## Syntax

```csharp
void CopyTo(Atom[] array, int index)
void CopyTo(KeyValuePair<string, Atom>[] array, int index)
```

Types: [Atom](../../1-atom/index.md)

## Params

| Name | Description |
| --- | --- |
| array | The array that is the destination for the elements. |
| index | The zero-based index in array at which copying begins. |

## Notes

Copies the elements of the dictionary to an array starting at a particular array index.

The array must be one-dimensional and have zero-based indexing.

The implementation of ICollection.CopyTo copies KeyValuePair\<string, Atom> values to the array if the element type of the array is compatible. Otherwise, it copies DictionaryEntry values to the array.
