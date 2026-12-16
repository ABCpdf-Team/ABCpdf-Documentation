# EntrySubtype Property

| Type | Default Value | Read Only | Description |
| --- | --- | --- | --- |
| `string` | null | No | Represents the "Subtype" entry of the postscript xobject dictionary object. |

## Notes

Represents the "Subtype" entry of the postscript xobject dictionary object.

It is a required entry defined as part of the PDF 1.1 specification. PostScript XObjects were deprecated in PDF 1.3 and are not part of PDF 2.0.

It contains a string representing a PDF name object.

This item must always be provided and must always take the value "PS".

For definitive details see:.

[The ISO PDF Specification, ISO 32000-1:2008 PDF 1.7; Table: 88, page 202.](https://opensource.adobe.com/dc-acrobat-sdk-docs/standards/pdfstandards/pdf/PDF32000_2008.pdf#page=210)
