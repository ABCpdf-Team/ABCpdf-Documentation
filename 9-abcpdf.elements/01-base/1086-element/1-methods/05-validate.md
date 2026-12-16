# Validate Function

Validate this object and report any inconsistencies.

## Syntax

```csharp
virtual void Validate(Validation validation)
```

Types: [Validation](../../0007-validation/index.md)

## Params

| Name | Description |
| --- | --- |
| validation | The [Validation](../../0007-validation/index.md) object which will receive validation results and progress. |

## Notes

Validate this object and report any inconsistencies.

The validation of one object involves validating the properties of the object. Since the properties are often objects themselves, the process can be quite involved.

The checks follow ISO 32000-2 (PDF 2.0). They cover required entries, including entries which are only required in certain circumstances, the values and ranges allowed for each entry, the number of items in arrays and whether entries must be direct or indirect objects. Rules which depend on the wider document, such as on the parent of an object, are generally not checked.

Some rules depend on the PDF version of the document. For example, from PDF 2.0 an annotation needs an appearance dictionary unless it is a popup, link or projection annotation or its rectangle is a point, and the standard 14 fonts need FirstChar, LastChar, Widths and FontDescriptor entries.
