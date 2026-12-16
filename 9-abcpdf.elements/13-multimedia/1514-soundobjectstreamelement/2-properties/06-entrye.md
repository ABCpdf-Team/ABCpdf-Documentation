# EntryE Property

| Type | Default Value | Read Only | Description |
| --- | --- | --- | --- |
| `string` | null | No | Represents the "E" entry of the sound object stream object. |

## Notes

Represents the "E" entry of the sound object stream object.

It is an optional entry defined as part of the PDF 1.2 specification. It was deprecated in PDF 2.0.

It contains a string representing a PDF name object.

The PDF specification states that this item assumes a value of "Raw" if no value has been provided.

This item may take one of the following valid values:.

- Raw
- Signed
- ALaw
- muLaw

For definitive details see:.

[The ISO PDF Specification, ISO 32000-1:2008 PDF 1.7; Table: 294, page 506.](https://opensource.adobe.com/dc-acrobat-sdk-docs/standards/pdfstandards/pdf/PDF32000_2008.pdf#page=514)

[The ISO PDF Specification, ISO 32000-2:2017 PDF 2.0; Table: 305, page 633.](https://www.iso.org/standard/63534.html)

The E entry names the sample encoding: Raw for unsigned samples, Signed for signed linear samples, muLaw for ITU-T G.711 mu-law, and ALaw for ITU-T G.711 A-law.
