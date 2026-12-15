# ContentStreamScanner Function

Create a new [ContentStreamScanner](../index.md).

## Syntax

```csharp
ContentStreamScanner()
ContentStreamScanner(ContentStreamScanner sibling)
```

Types: [ContentStreamScanner](../index.md)

## Params

| Name | Description |
| --- | --- |
| sibling | A scanner which contains cached data. |

## Notes

Create a new [ContentStreamScanner](../index.md).

A [ContentStreamScanner](../index.md) will cache useful resources as they are needed. If you are creating multiple [ContentStreamScanners](../index.md) for the same document you can share this cache to increase efficiency.

To share cached data in this way pass in a sibling scanner previously used to scan a content stream in the same doc.
