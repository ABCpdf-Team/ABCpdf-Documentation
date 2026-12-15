# Add Function

Add an item to the end of the collection.

## Syntax

```csharp
int Add(Field value)
```

Types: [Field](../../field/index.md)

Throws: NotSupportedException.

## Params

| Name | Description |
| --- | --- |
| value | The item to be added. |

## Notes

This method adds an item to the collection.

All Fields collections are read only so calling this function will generate a NotSupportedException.
