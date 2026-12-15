# Remove Function

Removes an Atom from the array.

## Syntax

```csharp
bool Remove(Atom value)
```

Types: [Atom](../../1-atom/index.md)

## Params

| Name | Description |
| --- | --- |
| value | The Atom to be removed. |
| return | True if the Atom is removed, otherwise false. |

## Notes

When an Atom is removed the elements that follow the removed element move up to occupy the vacated spot.
