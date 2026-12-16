# ValidatePDF Example Project

## Project

The Elements namespace allows structured access to the PDF Objects that exist.

As part of this structure it is possible to validate each of the objects in a document to ensure that they conform to the PDF Specification.

The validation covers the properties that each object may contain, the values that each property may take and the version of the PDF specification that is required for these properties to be valid.

This project shows how to use the Elements namespace to validate documents and report any information or irregularities.

The ValidationUtilities class can check a single file or a whole folder, writing a report to a log file. You can choose which checks to make: the objects in the document, the page content streams and stream compression. You can also choose whether to list the features used which are deprecated in PDF 2.0. The settings used are written at the top of each report.

Each problem is reported against the indirect object that holds it, followed by the path to the item within that object, for example "Missing Required Entry: Object 83 /FirstChar (Type1FontElement)." or "Object 7 /MK/BG\[2\]" for an item inside an array. The name in brackets is the Element class which made the check.

It can also report orphaned objects which are not referenced by anything. So it is useful for finding out why a PDF fails a preflight check or will not open in some viewers, or for checking which PDF version a file requires.
