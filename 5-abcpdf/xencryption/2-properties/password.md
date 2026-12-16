# Password Property

| Type | Default Value | Read Only | Description |
| --- | --- | --- | --- |
| `string` | "" | No | The user password. |

## Notes

This property determines or reflects the user password for the document.

You can open and view an encrypted document with either the user or the owner password. However only the owner has full control over the document. The user may have a restricted set of permissions.

Typically the user password is left blank to allow all users to view the document.

For documents of [Type](type.md) 4 or below, passwords are limited to the characters in the PDFDocEncoding character set, which covers most Western European text. Saving such a document with a password which uses other characters gives an error. Type 5 accepts any Unicode password.

Documents written by earlier versions of ABCpdf keep their existing password encoding until a password, the Type or the key length is changed.

When you read a Type 5 document using the owner password, the user password cannot be worked out from the owner password. If it cannot be determined, this property returns an empty string and [UserPasswordKnown](https://www.websupergoo.com/helppdfnet/source/5-abcpdf/xencryption/2-properties/userpasswordknown.htm) is false. When you save, the existing user password is retained. However if you change the encryption Type or key length, a new encryption key is needed, and you must supply a user password. Setting this property to an empty string does not count, because that is the value it already reports. To remove a user password you do not know, save the document without encryption, read it back and encrypt it again.

For more information about the user and owner passwords see the [Doc.Encryption](../../doc/2-properties/encryption.md) property.

## Example

See the [Doc.Encryption](../../doc/2-properties/encryption.md) property.
