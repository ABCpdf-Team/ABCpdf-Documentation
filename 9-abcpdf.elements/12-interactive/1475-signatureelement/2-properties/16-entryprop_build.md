# EntryProp_Build Property

| Type | Default Value | Read Only | Description |
| --- | --- | --- | --- |
| [`SignatureBuildPropertiesElement`](https://www.websupergoo.com/helppdfnet/source/9-abcpdf.elements/12-interactive/2097-signaturebuildpropertieselement/default.htm) | null | No | Represents the "Prop_Build" entry of the signature dictionary object. |

## Notes

Represents the "Prop_Build" entry of the signature dictionary object.

It is an optional entry defined as part of the PDF 1.5 specification.

It contains a [SignatureBuildPropertiesElement](https://www.websupergoo.com/helppdfnet/source/9-abcpdf.elements/12-interactive/2097-signaturebuildpropertieselement/default.htm).

For definitive details see:.

[The ISO PDF Specification, ISO 32000-1:2008 PDF 1.7; Table: 252, page 469.](https://opensource.adobe.com/dc-acrobat-sdk-docs/standards/pdfstandards/pdf/PDF32000_2008.pdf#page=477)

[The ISO PDF Specification, ISO 32000-2:2017 PDF 2.0; Table: 255, page 567.](https://www.iso.org/standard/63534.html)

The Prop_Build dictionary records the application, signature handler and other software involved in creating the signature. ISO 32000 leaves its contents undefined; they are defined by Adobe in the Digital Signature Build Dictionary Specification.

Validation now checks its contents. Entries not defined by that specification are reported as unknown.
