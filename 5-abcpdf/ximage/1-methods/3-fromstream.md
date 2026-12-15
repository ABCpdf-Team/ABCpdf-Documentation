# FromStream Function

Creates an XImage from a Stream.

## Syntax

```csharp
static XImage FromStream(Stream stream, XReadOptions options)
```

Types: [XImage](../index.md), [XReadOptions](../../xreadoptions/index.md)

Throws: Exception.

## Params

| Name | Description |
| --- | --- |
| stream | The stream containing the graphic. |
| options | The settings for the read. The XImage takes ownership of this parameter. This may be null. |
| return | The resulting IndirectObject. |

## Notes

The stream will typically be one of the following types: JPEG, GIF, TIFF, BMP, PNG, PSD, PDB, EXIF, WMF, EMF, EPS, PS or SWF (Flash).

For details of additional formats which are supported and the way they are imported, see the [ReadModule](../../xreadoptions/2-properties/1-readmodule.md) property and the [Doc.Read](../../doc/1-methods/read.md) method.

The advantage of this method over [SetStream](setstream.md), is that you can specify the [ReadModule](../../xreadoptions/2-properties/1-readmodule.md) you would like to use. This allows precise control over the way that your graphics are imported.

In addition you can also control the way that transparency is treated using the [PreserveTransparency](../../xreadoptions/2-properties/preservetransparency.md) property.

The object takes the ownership of the XReadOptions, which is disposed of when the object is disposed of. You can make the object release the ownership without disposing of the XReadOptions using the parameterized overloads of [Dispose](4-dispose.md) and [Clear](clear.md). The XReadOptions must not be modified as long as the object has the ownership.

If the returned XImage has the [NeedsStream](../2-properties/needsstream.md) property set to true, you must ensure that the specified stream will remain present and unmodified until the XImage object is cleared, disposed of, or garbage-collected. When this happens the XImage takes ownership of the Stream, which is disposed of when the object is disposed of. You can make the object release the ownership, without disposing of the Stream using the parameterized overloads of [Dispose](4-dispose.md) and [Clear](clear.md).
