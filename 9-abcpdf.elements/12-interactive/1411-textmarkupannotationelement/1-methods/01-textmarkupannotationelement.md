# TextMarkupAnnotationElement Function

Create a new [TextMarkupAnnotationElement](../index.md).

## Syntax

```csharp
TextMarkupAnnotationElement()
TextMarkupAnnotationElement(Atom atom, IndirectObject host)
TextMarkupAnnotationElement(IndirectObject obj)
TextMarkupAnnotationElement(Element relation, CreationOptions options = CreationOptions.Default)
```

Types: [TextMarkupAnnotationElement](../index.md), [Element](../../../01-base/1086-element/index.md)

## Params

| Name | Description |
| --- | --- |
| atom | The Atom to be assigned to this [Element](../../../01-base/1086-element/index.md). |
| host | An IndirectObject. This can be any IndirectObject from the Soup but ideally should be one closely associated with the Atom. |
| obj | The IndirectObject to be assigned to this [Element](../../../01-base/1086-element/index.md). |
| relation | An [Element](../../../01-base/1086-element/index.md). This can be any [Element](../../../01-base/1086-element/index.md) in the Soup but ideally should be one closely associated with this [Element](../../../01-base/1086-element/index.md). |
| options | Options related to creation. For example this allows you to determine whether the [Element](../../../01-base/1086-element/index.md) should be created using an IndirectObject rather than just an Atom. |

## Notes

Create a new [TextMarkupAnnotationElement](../index.md).

The different constructors allow different ways of creating an [Element](../../../01-base/1086-element/index.md). Some are used for wrapping existing Atoms or IndirectObjects and others are for creating new ones.

The constructor taking a relation [Element](../../../01-base/1086-element/index.md) creates a new object in the document - it is typically the constructor you will want to use. Do not specify creation options unless you have very specific needs.

However for your first [Element](../../../01-base/1086-element/index.md) - one you can use as a relation for the others - you will need to wrap an existing IndirectObject inside an [Element](../../../01-base/1086-element/index.md). For this you might use code of the following form "[CatalogElement](../../../07-syntax/1081-catalogelement/index.md) root = new [CatalogElement](../../../07-syntax/1081-catalogelement/index.md)(doc.ObjectSoup.Catalog)".

The parameterless constructor allows you to create an empty [Element](../../../01-base/1086-element/index.md). By empty we mean it has no contents - no Atom within it. So before use an Atom must be Assigned or Created. In practice it is easiest to do this using one of the other constructors.

The atom and host constructor is used to wrap an existing Atom. It creates an [Element](../../../01-base/1086-element/index.md) and then Assigns the Atom to it. The result is a specialized [Element](../../../01-base/1086-element/index.md) which can be used to examine or modify the contents of the Atom.

The CreationOptions enumeration may take the following values:

- Default - Default creation options for this particular type of [Element](../../../01-base/1086-element/index.md).
- Indirect - Create [Element](../../../01-base/1086-element/index.md) containing an IndirectObject.
- Direct - Create [Element](../../../01-base/1086-element/index.md) containing an Atom.

## Example

This code snippet is taken from Annotations.cs line 1746 in the Annotations example project.

```csharp
TextMarkupAnnotationElement annot = new TextMarkupAnnotationElement(AnnotationElement.Object);
annot.EntrySubtype = markupType;
annot.EntryQuadPoints = Array.ConvertAll(quadPoints.Split(new char[] { ' ' }), s => double.Parse(s, NumberFormatInfo.InvariantInfo));
AnnotationElement = annot;
Color = color;
```

Types: [TextMarkupAnnotationElement](../index.md), [AnnotationElement](../../1391-annotationelement/index.md)

This code snippet is taken from Annotations.cs line 1767 in the Annotations example project.

```csharp
XRect rect = new XRect(Form.Doc.GetInfo(id, "Rect"));
TextMarkupAnnotationElement annot = new TextMarkupAnnotationElement(AnnotationElement.Object);
annot.EntrySubtype = markupType;
annot.EntryQuadPoints = new double[] { rect.Left, rect.Top, rect.Right, rect.Top, rect.Left, rect.Bottom, rect.Right, rect.Bottom };
annot.EntryRect = new RectangleElement(ArrayAtom.FromXRect(rect), annot.Host);
AnnotationElement = annot;
Color = color;
```

Types: [TextMarkupAnnotationElement](../index.md), [RectangleElement](../../../07-syntax/0017-rectangleelement/index.md), [AnnotationElement](../../1391-annotationelement/index.md)

This code snippet is taken from Annotations.cs line 1784 in the Annotations example project.

```csharp
XRect rect = Form.Doc.Rect;
TextMarkupAnnotationElement annot = new TextMarkupAnnotationElement(AnnotationElement.Object);
annot.EntrySubtype = markupType;
annot.EntryQuadPoints = new double[] { rect.Left, rect.Top, rect.Right, rect.Top, rect.Left, rect.Bottom, rect.Right, rect.Bottom };
annot.EntryRect = new RectangleElement(ArrayAtom.FromXRect(rect), annot.Host);
AnnotationElement = annot;
Color = color;
```

Types: [TextMarkupAnnotationElement](../index.md), [RectangleElement](../../../07-syntax/0017-rectangleelement/index.md), [AnnotationElement](../../1391-annotationelement/index.md)
