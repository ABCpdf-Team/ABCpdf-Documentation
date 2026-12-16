# EntryResources Property

| Type | Default Value | Read Only | Description |
| --- | --- | --- | --- |
| [`NameTreeNodeElement`](../../../07-syntax/1097-nametreenodeelement_t_/index.md)<[`StreamElement`](../../../07-syntax/1028-streamelement/index.md)> | null | No | Represents the "Resources" entry of the navigator dictionary object. |

## Notes

Represents the "Resources" entry of the navigator dictionary object.

It is a required entry defined as part of the PDF 1.7 Extension Level 3 specification. It is not part of PDF 2.0.

It contains a [NameTreeNodeElement](../../../07-syntax/1097-nametreenodeelement_t_/index.md) containing [StreamElements](../../../07-syntax/1028-streamelement/index.md).

For definitive details see:.

[Adobe Supplement to the ISO 32000, BaseVersion: 1.7, ExtensionLevel: 3; Table: 8.6d, page 34.](http://www.adobe.com/content/dam/Adobe/en/devnet/acrobat/pdfs/adobe_supplement_iso32000.pdf#page=34)

[The ISO PDF Specification, ISO 32000-2:2017 PDF 2.0; Table: 160, page 454.](https://www.iso.org/standard/63534.html)

The resources dictionary holds additional PDF resources such as fonts and images that the navigator component needs to render the portfolio interface.
