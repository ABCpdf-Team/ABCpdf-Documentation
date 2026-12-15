# Remove Function

Removes a Bookmark from the list.

## Syntax

```csharp
bool Remove(Bookmark value)
```

Types: [Bookmark](../index.md)

## Params

| Name | Description |
| --- | --- |
| value | The Bookmark to be removed. |
| return | True if the Bookmark is removed, otherwise false. |

## Notes

When a Bookmark is removed the elements that follow the removed element move up to occupy the vacated spot.
