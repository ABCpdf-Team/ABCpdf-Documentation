# Elements Property

| Type | Default Value | Read Only | Description |
| --- | --- | --- | --- |
| `double[]` | n/a | No | The transform as an array of floating-point values. |

## Notes

The transform as an array of floating-point values.

Retrieve this array to get a copy of elements in this transform, assign an array to change the elements in the transform.

Windows coordinates are measured in distances from the top left of the drawing surface while PDF coordinates are measured from the bottom left.

Remember that transforms operate on the underlying PDF coordinates rather than on any Windows coordinates. So by specifying a rotation around the origin you are specifying a rotation anchored at the bottom left of the document page.
