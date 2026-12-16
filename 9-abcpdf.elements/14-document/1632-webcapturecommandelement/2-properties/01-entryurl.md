# EntryURL Property

| Type | Default Value | Read Only | Description |
| --- | --- | --- | --- |
| `string` | null | No | Represents the "URL" entry of the web capture command dictionary object. |

## Notes

Represents the "URL" entry of the web capture command dictionary object.

It is a required entry defined as part of the PDF 1.3 specification. It was deprecated in PDF 2.0.

It contains a string representing a PDF string object.

This is encoded as a string using single byte ASCII encoding.

For definitive details see:.

[The ISO PDF Specification, ISO 32000-1:2008 PDF 1.7; Table: 357, page 624.](https://opensource.adobe.com/dc-acrobat-sdk-docs/standards/pdfstandards/pdf/PDF32000_2008.pdf#page=632)

[The ISO PDF Specification, ISO 32000-2:2017 PDF 2.0; Table: 393, page 804.](https://www.iso.org/standard/63534.html)

The URL entry holds the URL requested by this capture command as a byte string, the starting point from which the spider retrieved content.
