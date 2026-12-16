# EntryEF Property

| Type | Default Value | Read Only | Description |
| --- | --- | --- | --- |
| `IList<string>` | null | No | Represents the "EF" entry of the ur transform parameters dictionary object. |

## Notes

Represents the "EF" entry of the ur transform parameters dictionary object.

It is an optional entry defined as part of the PDF 1.6 specification. It was deprecated in PDF 2.0.

It contains an array which contains strings, representing PDF name objects.

Each item may take one of the following valid values:

- Create
- Delete
- Modify
- Import

For definitive details see:.

[The ISO PDF Specification, ISO 32000-1:2008 PDF 1.7; Table: 255, page 473.](https://opensource.adobe.com/dc-acrobat-sdk-docs/standards/pdfstandards/pdf/PDF32000_2008.pdf#page=481)

[The ISO PDF Specification, ISO 32000-2:2017 PDF 2.0; Table: 258, page 572.](https://www.iso.org/standard/63534.html)

The EF (embedded files) array lists names granting rights related to embedded file attachments, such as Create to add new attachments and Import to save attachments to disk.
