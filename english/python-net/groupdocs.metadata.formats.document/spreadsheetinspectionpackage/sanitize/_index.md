---
title: sanitize method
second_title: GroupDocs.Metadata for Python via .NET API References
description: "Removes writable metadata properties from the package."
type: docs
url: /python-net/groupdocs.metadata.formats.document/spreadsheetinspectionpackage/sanitize/
is_root: false
weight: 1050
---


## sanitize

Removes writable metadata properties from the package.

The operation is recursive so it affects all nested packages as well.

```python
def sanitize(self):
    ...
```

**Returns:** int: The number of affected properties.

### Example

```python
from groupdocs.metadata import Metadata

def remove_metadata(input_path, output_path):
    with Metadata(input_path) as metadata:
        removed = metadata.sanitize()
        print(f"Removed {removed} properties")
        metadata.save(output_path)
```

### See Also
* class [`SpreadsheetInspectionPackage`](/metadata/python-net/groupdocs.metadata.formats.document/spreadsheetinspectionpackage/)
