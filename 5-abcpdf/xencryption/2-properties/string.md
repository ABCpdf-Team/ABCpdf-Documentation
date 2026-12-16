# String Property

| Type | Default Value | Read Only | Description |
| --- | --- | --- | --- |
| `string` | Variable | No | The encryption settings as a string. |

## Notes

A string representation of the encryption settings.

This covers all the properties of this class and can be used for a save and restore stack.

Note that this string includes the user and owner passwords in plain text. Take care not to write it to logs or anywhere else it might be seen.
