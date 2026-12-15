# FromGray Function

Create an XColor from a grayscale value.

## Syntax

```csharp
static XColor FromGray(int gray)
static XColor FromGray(double gray)
```

Types: [XColor](../index.md)

## Params

| Name | Description |
| --- | --- |
| gray | The amount of black (0 to 255) |
| return | The resulting XColor. |

## Notes

Create an XColor from a grayscale value ranging between zero and 255.

The value represents the amount of black ink so zero indicates white and 255 indicates black.
