# EntryTrapRegions Property

| Type | Default Value | Read Only | Description |
| --- | --- | --- | --- |
| [`ArrayElement`](../../../01-base/0001-arrayelement_t_/index.md)<[`Element`](../../../01-base/1086-element/index.md)> | null | No | Represents the "TrapRegions" entry of the trap network appearance stream object. |

## Notes

Represents the "TrapRegions" entry of the trap network appearance stream object.

It is an optional entry defined as part of the PDF 1.0 specification. It was deprecated in PDF 2.0.

It contains an array which contains [Elements](../../../01-base/1086-element/index.md). To read an item as a trap region, wrap it in a [TrapRegionElement](https://www.websupergoo.com/helppdfnet/source/9-abcpdf.elements/14-document/2101-trapregionelement/default.htm).

For definitive details see:.

[The ISO PDF Specification, ISO 32000-1:2008 PDF 1.7; Table: 367, page 638.](https://opensource.adobe.com/dc-acrobat-sdk-docs/standards/pdfstandards/pdf/PDF32000_2008.pdf#page=646)

[The ISO PDF Specification, ISO 32000-2:2017 PDF 2.0; Table: 404, page 822.](https://www.iso.org/standard/63534.html)

The TrapRegions entry holds an array of references to trap region objects, which define the trapping zones of the page and the trapping parameters used in each. Trap regions are described in Adobe Technical Note #5620, Portable Job Ticket Format.
