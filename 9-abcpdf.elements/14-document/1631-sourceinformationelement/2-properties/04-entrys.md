# EntryS Property

| Type | Default Value | Read Only | Description |
| --- | --- | --- | --- |
| `int?` | null | No | Represents the "S" entry of the source information dictionary object. |

## Notes

Represents the "S" entry of the source information dictionary object.

It is an optional entry defined as part of the PDF 1.3 specification. It was deprecated in PDF 2.0.

It contains an integer representing a PDF numeric object.

The PDF specification states that this item assumes a value of 0 if no value has been provided.

For definitive details see:.

[The ISO PDF Specification, ISO 32000-1:2008 PDF 1.7; Table: 355, page 623.](https://opensource.adobe.com/dc-acrobat-sdk-docs/standards/pdfstandards/pdf/PDF32000_2008.pdf#page=631)

[The ISO PDF Specification, ISO 32000-2:2017 PDF 2.0; Table: 391, page 803.](https://www.iso.org/standard/63534.html)

The S entry holds an array of source information dictionaries for content assembled from multiple sources or through redirects, one per step in the retrieval chain.
