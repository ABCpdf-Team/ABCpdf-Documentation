# OwnerPassword Property

| Type | Default Value | Read Only | Description |
| --- | --- | --- | --- |
| `string` | "" | No | The owner password. |

## Notes

This property determines or reflects the owner password for the document.

You can open and view an encrypted document with either the user or the owner password. However only the owner has full control over the document. The user may have a restricted set of permissions.

When you read an encrypted document, you can find out whether you have owner access using the [OwnerPasswordKnown](https://www.websupergoo.com/helppdfnet/source/5-abcpdf/xencryption/2-properties/ownerpasswordknown.htm) property. If the password you supplied was the owner password, this property returns it. If the document was opened with the user password, or with no password, the owner password is not known and this property returns an empty string.

If you do not have owner access, the permissions in the document apply to you. You can find out what they are using properties like [CanPrint](canprint.md) and [CanFillForms](canfillforms.md).

ABCpdf is a component and does not enforce these permissions. Your software is responsible for respecting them. The PDF specification asks that the intent of the document creator be respected. Permissions are sometimes set more tightly than the creator intended, for example a form which you have been asked to fill in but which does not allow form filling. In this situation the right course is normally to ask the creator for the owner password or for a corrected document. If you decide to act on what you know of the creator's intent rather than on the permissions themselves, that decision and the responsibility for it are yours. For details see the [Legal Requirements Section](../../../1-introduction/8-legalrequirements.md).

If you save the document without changing the encryption settings, the original owner password is retained. If you change the user password, the encryption Type or the key length without supplying an owner password, the user password will be used as the owner password.

If the owner password is not known, setting this property to an empty string does not change anything, because that is the value it already reports.

For documents of [Type](type.md) 4 or below, passwords are limited to the characters in the PDFDocEncoding character set, which covers most Western European text. Saving such a document with a password which uses other characters gives an error. Type 5 accepts any Unicode password.

For more information about the user and owner passwords see the [Doc.Encryption](../../doc/2-properties/encryption.md) property.

## Example

See the [Doc.Encryption](../../doc/2-properties/encryption.md) property.

Also see example code in: [Doc Encryption Property](../../doc/2-properties/encryption.md).
