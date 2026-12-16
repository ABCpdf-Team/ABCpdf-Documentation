# EntryO Property

| Type | Default Value | Read Only | Description |
| --- | --- | --- | --- |
| `string` | null | No | Represents the "O" entry of the attribute object dictionary object. |

## Notes

Represents the "O" entry of the attribute object dictionary object.

It is a required entry defined as part of the PDF 1.0 specification.

It contains a string representing a PDF name object.

The value names the owner of the attributes: NSO, UserProperties, one of the standard owners listed in ISO 32000-2 Table 376 (such as Layout, List, PrintField, Table, Artifact or XML-1.00), or a second-class name. Link is an undocumented Adobe extension.

The specification defines this as exensible which means that it may contain entries in addition to those defined in the specification.

In fact almost all objects are extensible but the fact that it is explicitly mentioned, implies that extra entries should be regarded as normal rather than exceptional.

For further details see [The ISO PDF Specification, ISO 32000-1:2008 PDF 1.7; Table: Annex E, page 673](https://opensource.adobe.com/dc-acrobat-sdk-docs/standards/pdfstandards/pdf/PDF32000_2008.pdf#page=681).

For definitive details see:.

[The ISO PDF Specification, ISO 32000-1:2008 PDF 1.7; Table: 327, page 567.](https://opensource.adobe.com/dc-acrobat-sdk-docs/standards/pdfstandards/pdf/PDF32000_2008.pdf#page=575)

[The ISO PDF Specification, ISO 32000-2:2017 PDF 2.0; Table: 360, page 734.](https://www.iso.org/standard/63534.html)

The O entry names the attribute owner, identifying which specification defines the attribute names and values. Standard owners include Layout, List, Table, PrintField, and UserProperties.
