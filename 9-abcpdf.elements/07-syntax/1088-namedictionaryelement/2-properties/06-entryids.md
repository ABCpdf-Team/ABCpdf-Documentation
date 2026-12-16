# EntryIDS Property

| Type | Default Value | Read Only | Description |
| --- | --- | --- | --- |
| [`NameTreeNodeElement`](../../1097-nametreenodeelement_t_/index.md)<[`WebCaptureContentSetElement`](../../../14-document/1629-webcapturecontentsetelement/index.md)> | null | No | Represents the "IDS" entry of the name dictionary object. |

## Notes

Represents the "IDS" entry of the name dictionary object.

It is an optional entry defined as part of the PDF 1.3 specification. It was deprecated in PDF 2.0.

It contains a [NameTreeNodeElement](../../1097-nametreenodeelement_t_/index.md) containing [WebCaptureContentSetElements](../../../14-document/1629-webcapturecontentsetelement/index.md).

For definitive details see:.

[The ISO PDF Specification, ISO 32000-1:2008 PDF 1.7; Table: 31, page 81.](https://opensource.adobe.com/dc-acrobat-sdk-docs/standards/pdfstandards/pdf/PDF32000_2008.pdf#page=89)

[Adobe Supplement to the ISO 32000, BaseVersion: 1.7, ExtensionLevel: 3; Table: 3.28, page 23.](http://www.adobe.com/content/dam/Adobe/en/devnet/acrobat/pdfs/adobe_supplement_iso32000.pdf#page=23)

[The ISO PDF Specification, ISO 32000-2:2017 PDF 2.0; Table: 32, page 108.](https://www.iso.org/standard/63534.html)

The IDS entry references a name tree used by the web capture mechanism to map web capture identifiers to web capture page sets. These identifiers link captured pages back to their source URLs.
