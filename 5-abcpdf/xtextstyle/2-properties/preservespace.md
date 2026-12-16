# PreserveSpace Property

| Type | Default Value | Read Only | Description |
| --- | --- | --- | --- |
| `bool` | false | No | Whether to preserve white space characters for plain text. |

## Notes

This property determines whether white space characters are preserved when [Doc.AddText](../../doc/1-methods/addtext.md) is called. It does not affect [Doc.AddTextStyled](../../doc/1-methods/addtextstyled.md), where white space is handled according to the HTML.

White space here means spaces, tabs, carriage returns, line feeds and form feeds. Non-breaking spaces are not white space for this purpose and are always kept.

When the property is false (the default), white space at the edges of lines is ignored for layout:

- When text wraps onto a new line, white space at the start of that line is skipped, so the new line starts with the next visible character.
- White space at the start and end of each line is left out when the line is positioned, so lines which are centered, right aligned or justified line up on their visible text.
- White space left over after the last line which fits is not counted as text which did not fit. So if only white space is left over the text is not regarded as truncated - for example when you call [Doc.GetInfo](../../doc/1-methods/getinfo.md) with "Truncated".

When the property is true, these spaces are kept. A line which wraps keeps any white space at its start, white space at the start and end of a line takes up room when the line is aligned, and white space which does not fit is regarded as truncated text. Line break characters are still treated as line breaks. Use this when the spaces in your text are significant - for example when you use them to indent or align plain text.

This property also applies when text is measured, for example using the [MeasureTextOperation.PreserveSpace](../../../8-abcpdf.operations/s-measuretextoperation/2-properties/07-preservespace.md) property, so that measurements match the text as it would be added.
