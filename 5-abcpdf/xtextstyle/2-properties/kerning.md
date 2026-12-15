# Kerning Property

| Type | Default Value | Read Only | Description |
| --- | --- | --- | --- |
| `KerningType` | KerningType.Default | No | The kerning method. |

## Notes

The kerning method.

Kerning is similar to [character spacing](charspacing.md) in that it controls how far apart two characters are. However rather than being a constant, it is a value which is determined by the two characters themselves. So the kerning for "tt" would likely be different than for "te".

The KerningType enumeration may take the following values:

- None - No kerning. This also turns off kerning when text shaping is used.
- Default - Applies kerning. When text shaping is used, combinations involving white space characters are not kerned by the text shaping engine.
- DefaultWithWhiteSpace - Applies kerning. White space characters are treated equally to other characters.

The default kerning method is based around the kerning tables in the TrueType or OpenType font file. Not all fonts contain kerning tables so not all fonts will kern.

When text shaping is not used - for example when the text [Direction](direction.md) is left at Default - kerning is applied pair by pair, using the kerning pairs in the font.

If all the following conditions are met then the text shaping engine is engaged. It applies the font's kerning directly, which also allows for kerning that depends on the surrounding characters rather than on a single pair.

- The [Direction](direction.md) is set to LeftToRight or RightToLeft.
- The font is embedded using the Unicode language.
- The [Shaping](shaping.md) property indicates that shaping should occur.

When text shaping is used, combinations involving white space characters are kerned in the same way as text that is not shaped, using the kerning pairs in the font. If you prefer the text shaping engine to kern these combinations too, you should specify DefaultWithWhiteSpace.

## Example

The following shows how to insert a table of contents while disabling kerning.

```csharp
string text = File.ReadAllText("../Rez/tableofcontents.txt");
text = text.Replace("\r", "<br>"); // make our carriage returns into breaks
text = text.Replace(" ", "     "); // make our indent at start of line into nbsp
using var doc = new Doc();
doc.TextStyle.Size = 36;
doc.TextStyle.Kerning = XTextStyle.KerningType.None;
doc.Rect.Inset(10, 10);
doc.Page = doc.AddPage();
doc.AddTextStyled(text.Replace(" ~", "<leader>.</leader>"));
doc.Save("TableOfContentsWithLeaders.pdf");
```

Using the following input text.

```text
Chapter 1: Getting Started ~1
Introduction ~2
Next Steps ~3
Chapter 2: What To Do ~4
Some Difficult Bits ~15
Some More Difficult Bits ~20
Chapter 3: In Conclusion ~21
Summary ~22
Endword ~23
```

We get the following output.

![TableOfContentsWithLeaders.pdf](../../../images/pdf/TableOfContentsWithLeaders.pdf.png)\
TableOfContentsWithLeaders.pdf

Also see example code in: [FontObject RuneWidths Property](../../../6-abcpdf.objects/fontobject/2-properties/runewidths.md), [FontObject Widths Property](../../../6-abcpdf.objects/fontobject/2-properties/widths.md).
