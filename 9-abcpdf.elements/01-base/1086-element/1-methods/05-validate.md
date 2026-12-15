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

The validation of one object involves validating the properties of the object. Since.

the properties are often objects themselves, the process can be quite involved.
