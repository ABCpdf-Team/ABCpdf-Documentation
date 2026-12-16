# EntryMDP Property

| Type | Default Value | Read Only | Description |
| --- | --- | --- | --- |
| [`SignatureFieldMDPElement`](https://www.websupergoo.com/helppdfnet/source/9-abcpdf.elements/12-interactive/2096-signaturefieldmdpelement/default.htm) | null | No | Represents the "MDP" entry of the signature field seed value dictionary object. |

## Notes

Represents the "MDP" entry of the signature field seed value dictionary object.

It is an optional entry defined as part of the PDF 1.6 specification.

It contains a [SignatureFieldMDPElement](https://www.websupergoo.com/helppdfnet/source/9-abcpdf.elements/12-interactive/2096-signaturefieldmdpelement/default.htm).

For definitive details see:.

[The ISO PDF Specification, ISO 32000-1:2008 PDF 1.7; Table: 234, page 448.](https://opensource.adobe.com/dc-acrobat-sdk-docs/standards/pdfstandards/pdf/PDF32000_2008.pdf#page=456)

[Adobe Supplement to the ISO 32000, BaseVersion: 1.7, ExtensionLevel: 3; Table: 8.83, page 44.](http://www.adobe.com/content/dam/Adobe/en/devnet/acrobat/pdfs/adobe_supplement_iso32000.pdf#page=44)

[The ISO PDF Specification, ISO 32000-2:2017 PDF 2.0; Table: 237, page 543.](https://www.iso.org/standard/63534.html)

The MDP dictionary constrains the type of signature applied to the field. Its P entry is 0 for an approval signature, or 1 to 3 for a certification signature with the matching DocMDP permissions.
