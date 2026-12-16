# EntryStyle Property

| Type | Default Value | Read Only | Description |
| --- | --- | --- | --- |
| [`FontStyleElement`](https://www.websupergoo.com/helppdfnet/source/9-abcpdf.elements/09-text/2095-fontstyleelement/default.htm) | null | No | Represents the "Style" entry of the font descriptor object. |

## Notes

Represents the "Style" entry of the font descriptor object.

It is an optional entry defined as part of the PDF 1.0 specification.

It contains a [FontStyleElement](https://www.websupergoo.com/helppdfnet/source/9-abcpdf.elements/09-text/2095-fontstyleelement/default.htm).

For definitive details see:.

[The ISO PDF Specification, ISO 32000-1:2008 PDF 1.7; Table: 122, page 281.](https://opensource.adobe.com/dc-acrobat-sdk-docs/standards/pdfstandards/pdf/PDF32000_2008.pdf#page=289)

[The ISO PDF Specification, ISO 32000-2:2017 PDF 2.0; Table: 120, page 341.](https://www.iso.org/standard/63534.html)

[The ISO PDF Specification, ISO 32000-1:2008 PDF 1.7; Table: 124, page 285.](https://opensource.adobe.com/dc-acrobat-sdk-docs/standards/pdfstandards/pdf/PDF32000_2008.pdf#page=293)

Style is a dictionary describing the style of the glyphs in a CIDFont. Its only defined entry is Panose, which classifies the font so that a similar substitute font can be chosen if the font is not available. It is meaningful only in CIDFont descriptors.
