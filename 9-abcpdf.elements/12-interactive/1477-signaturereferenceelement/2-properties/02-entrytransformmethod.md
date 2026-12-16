# EntryTransformMethod Property

| Type | Default Value | Read Only | Description |
| --- | --- | --- | --- |
| `string` | null | No | Represents the "TransformMethod" entry of the signature reference dictionary object. |

## Notes

Represents the "TransformMethod" entry of the signature reference dictionary object.

It is a required entry defined as part of the PDF 1.5 specification.

It contains a string representing a PDF name object.

This item may take one of the following valid values:.

- DocMDP
- UR
- FieldMDP
- Identity (deprecated in PDF 1.7)

For definitive details see:.

[The ISO PDF Specification, ISO 32000-1:2008 PDF 1.7; Table: 253, page 469.](https://opensource.adobe.com/dc-acrobat-sdk-docs/standards/pdfstandards/pdf/PDF32000_2008.pdf#page=477)

[The ISO PDF Specification, ISO 32000-2:2017 PDF 2.0; Table: 256, page 568.](https://www.iso.org/standard/63534.html)

The transform method name selects the processing applied before hashing. DocMDP constrains modification level; FieldMDP covers specific fields; UR enables usage rights; Identity applies no transform.
