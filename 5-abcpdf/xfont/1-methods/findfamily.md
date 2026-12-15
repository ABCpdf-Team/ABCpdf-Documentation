# FindFamily Function

Find all the fonts belonging to a particular family.

## Syntax

```csharp
static XFont[] FindFamily(string family)
static XFont[] FindFamily(string family, Store store)
```

Types: [XFont](../index.md), [Store](../../xfont.store/index.md)

## Params

| Name | Description |
| --- | --- |
| family | The name of the font family. |
| store | A font store to use in addition to the fonts installed on the system. Null values are ignored. |
| return | The set of matching fonts. |

## Notes

This function finds all the fonts belonging to a particular font family.
