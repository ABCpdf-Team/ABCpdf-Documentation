# ToString Function

Returns a string representation of the object.

## Syntax

```csharp
override string ToString()
```

## Params

| Name | Description |
| --- | --- |
| return | The string representation of the object. |

## Notes

This method returns the string value of the object. This is equivalent to reading the [String](../2-properties/string.md) property of the object.

Note that this string includes the user and owner passwords in plain text. Take care not to write it to logs or anywhere else it might be seen.
