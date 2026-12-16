# EntryP Property

| Type | Default Value | Read Only | Description |
| --- | --- | --- | --- |
| `int?` | null | No | Represents the "P" entry of the public-key security handler encryption dictionary object. |

## Notes

Represents the "P" entry of the public-key security handler encryption dictionary object.

It is a required entry defined as part of the PDF 1.3 specification. It was removed in ISO 32000-2:2020 (PDF 2.0).

It contains an integer representing a PDF numeric object.

For definitive details see:.

[The ISO PDF Specification, ISO 32000-1:2008 PDF 1.7; Table: 23, page 65.](https://opensource.adobe.com/dc-acrobat-sdk-docs/standards/pdfstandards/pdf/PDF32000_2008.pdf#page=73)

[The ISO PDF Specification, ISO 32000-2:2017 PDF 2.0; Table: 23, page 86.](https://www.iso.org/standard/63534.html)

[The ISO PDF Specification, ISO 32000-2:2020 PDF 2.0; Table: 23, note (2020).](https://www.iso.org/standard/75839.html)

P holds the access permission flags, using the bit definitions of the public-key security handler. For these handlers the permissions that actually apply are carried inside the CMS objects in the Recipients entry, one set of permissions per recipient list, and are recovered when the document is decrypted.

ISO 32000-1 listed P in this dictionary. ISO 32000-2:2020 removed it, noting that it was specified in error and prevented interoperable implementations. PDF 2.0 files should not include it, and processors should use the permissions of the recipient list that matched rather than this value.

Validation reports a missing P only for documents before PDF 2.0. GetEntryVersion reports it as PDF 1.3 and deprecated in PDF 2.0.
