# EntryR Property

| Type | Default Value | Read Only | Description |
| --- | --- | --- | --- |
| `int?` | null | No | Represents the "R" entry of the signature dictionary object. |

## Notes

Represents the "R" entry of the signature dictionary object.

It is an optional entry defined as part of the PDF 1.3 specification. It should not be used from PDF 1.5 and was deprecated in PDF 2.0.

It contains an integer representing a PDF numeric object.

For definitive details see:.

[The ISO PDF Specification, ISO 32000-1:2008 PDF 1.7; Table: 252, page 469.](https://opensource.adobe.com/dc-acrobat-sdk-docs/standards/pdfstandards/pdf/PDF32000_2008.pdf#page=477)

[The ISO PDF Specification, ISO 32000-2:2017 PDF 2.0; Table: 255, page 567.](https://www.iso.org/standard/63534.html)

The R entry is the version number of the signature format used. It is informational and not used in cryptographic verification.
