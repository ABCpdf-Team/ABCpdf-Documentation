# GetTextRenderingMatrix Function

Get the current Text Rendering Matrix (Trm).

## Syntax

```csharp
XTransform GetTextRenderingMatrix(GraphicsState state)
```

Types: [XTransform](../../../5-abcpdf/xtransform/index.md), [GraphicsState](../../i-contentstreamscanner.graphicsstate/index.md)

## Params

| Name | Description |
| --- | --- |
| state | The current graphics state. |
| return | The Text Rendering Matrix. |

## Notes

Get the current Text Rendering Matrix (Trm).

This transformation matrix encompasses all text state parameters and can be used to place text for output.

The Trm is part of the PDF Specification and is defined precisely in the documentation for this.
