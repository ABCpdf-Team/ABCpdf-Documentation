# Intersect Function

Intersects this rectangle with another rectangle.

## Syntax

```csharp
void Intersect(XRect rect)
```

Types: [XRect](../index.md)

## Params

| Name | Description |
| --- | --- |
| rect | Another rectangle. The supplied rectangle is left unchanged by this function. |

## Notes

This rectangle becomes the intersection of this rectangle and the supplied rectangle.

If a null rectangle is passed, this rectangle will remain unchanged.
