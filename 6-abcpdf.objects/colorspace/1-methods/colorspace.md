# ColorSpace Constructor

Construct a ColorSpace.

## Syntax

```csharp
ColorSpace(ObjectSoup soup)
ColorSpace(ObjectSoup soup, ColorSpaceType type)
```

Types: [ObjectSoup](../../2-objectsoup/index.md), [ColorSpaceType](../2-properties/colorspacetype.md)

## Params

| Name | Description |
| --- | --- |
| soup | The ObjectSoup to contain the newly created StreamObject. |
| type | The type of color space required. |

## Notes

Create a ColorSpace.

If a color space is not specified the default of DeviceRGB will be used.

## Example

See the [PixMap.Recolor](../../pixmap/1-methods/recolor.md) function.
