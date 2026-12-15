# FromXImage Function

PixMap static constructor

## Syntax

```csharp
static PixMap FromXImage(ObjectSoup soup, XImage image)
```

Types: [ObjectSoup](../../2-objectsoup/index.md), [XImage](../../../5-abcpdf/ximage/index.md)

## Params

| Name | Description |
| --- | --- |
| soup | The ObjectSoup to contain the newly created PixMap. |
| image | The XImage from which the PixMap should be created. |

## Notes

This method allows you to create a PixMap directly from an XImage object.

The PixMap that is created exists within the current Doc.Soup but is not linked into any pages.

To link the PixMap into a page it needs to be added as a resource and then drawn from the content stream of the page.
