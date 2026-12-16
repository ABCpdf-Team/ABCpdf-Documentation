# Keys Property

| Type | Default Value | Read Only | Description |
| --- | --- | --- | --- |
| `DictAtom.KeyCollection` | n/a | Yes | Get the collection of the keys in the dictionary. |

## Notes

Get the collection of the keys in the dictionary.

DictAtom.KeyCollection implements ICollection\<string> and ICollection.

Keys are PDF names. They are converted to and from text in the same way as [NameAtom.Text](../../nameatom/2-properties/text.md), so a key taken from this collection can always be used to look up its entry, even if the name is not valid UTF-8.
