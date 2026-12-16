# EntryCO Property

| Type | Default Value | Read Only | Description |
| --- | --- | --- | --- |
| `string` | null | No | Represents the "CO" entry of the sound object stream object. |

## Notes

Represents the "CO" entry of the sound object stream object.

It is an optional entry defined as part of the PDF 1.2 specification. It was deprecated in PDF 2.0.

It contains a string representing a PDF name object.

For definitive details see:.

[The ISO PDF Specification, ISO 32000-1:2008 PDF 1.7; Table: 294, page 507.](https://opensource.adobe.com/dc-acrobat-sdk-docs/standards/pdfstandards/pdf/PDF32000_2008.pdf#page=515)

[The ISO PDF Specification, ISO 32000-2:2017 PDF 2.0; Table: 305, page 634.](https://www.iso.org/standard/63534.html)

The CO entry names the compression codec for the audio data when a non-standard encoding is used. This name identifies the codec to the media player.
