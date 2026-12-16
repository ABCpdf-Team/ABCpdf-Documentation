# Text Property

| Type | Default Value | Read Only | Description |
| --- | --- | --- | --- |
| `string` | n/a | No | The text of the name. |

## Notes

The text of the name.

A PDF name is a sequence of bytes rather than text, and two names are the same only if their bytes match exactly. When a name is read as text, its bytes are interpreted as UTF-8. When text is assigned, it is stored as UTF-8.

Some applications write names containing bytes that are not valid UTF-8, for example /Bris#E9 in which E9 is a Latin-1 é. So that these bytes are not lost, each byte that is not part of valid UTF-8 is represented by the character U+E000 plus the byte value (U+E080 to U+E0FF), and these characters are converted back into the single byte. So /Bris#E9 has the Text "Bris\\uE0E9", and assigning "Bris\\uE0E9" gives /Bris#E9 again. This means that the text of any name can be used to find or recreate exactly the same name.

Note that "Brisé" is a different name from /Bris#E9 because it is stored as UTF-8, which gives /Bris#C3#A9.
