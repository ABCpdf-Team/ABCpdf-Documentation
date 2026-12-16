# EntryFD Property

| Type | Default Value | Read Only | Description |
| --- | --- | --- | --- |
| [`DictElement`](../../../01-base/0003-dictelement_t_/index.md)<[`FontDescriptorMetricsElement`](https://www.websupergoo.com/helppdfnet/source/9-abcpdf.elements/09-text/2094-fontdescriptormetricselement/default.htm)> | null | No | Represents the "FD" entry of the font descriptor object. |

## Notes

Represents the "FD" entry of the font descriptor object.

It is an optional entry defined as part of the PDF 1.0 specification.

It contains a dictionary of [FontDescriptorMetricsElement](https://www.websupergoo.com/helppdfnet/source/9-abcpdf.elements/09-text/2094-fontdescriptormetricselement/default.htm) objects, keyed by the name of a class of glyphs.

For definitive details see:.

[The ISO PDF Specification, ISO 32000-1:2008 PDF 1.7; Table: 122, page 281.](https://opensource.adobe.com/dc-acrobat-sdk-docs/standards/pdfstandards/pdf/PDF32000_2008.pdf#page=289)

[The ISO PDF Specification, ISO 32000-2:2017 PDF 2.0; Table: 120, page 341.](https://www.iso.org/standard/63534.html)

[The ISO PDF Specification, ISO 32000-1:2008 PDF 1.7; Table: 124, page 285.](https://opensource.adobe.com/dc-acrobat-sdk-docs/standards/pdfstandards/pdf/PDF32000_2008.pdf#page=293)

FD is used in CIDFont descriptors. Its keys name classes of glyphs in the CIDFont, for example Proportional or Kana, and each value is a font descriptor whose metrics override those of this descriptor for that class only.

The class names depend on the character collection given by the CIDSystemInfo of the CIDFont.
