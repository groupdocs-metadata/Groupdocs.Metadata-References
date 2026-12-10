---
title: sanitize method
second_title: GroupDocs.Metadata for Python via .NET API References
description: "Removes writable metadata properties from the package."
type: docs
url: /python-net/groupdocs.metadata.formats.document/presentationinspectionpackage/sanitize/
is_root: false
weight: 1040
---


## sanitize

Removes writable metadata properties from the package. The operation is recursive so it affects all nested packages as well.

```python
def sanitize(self):
    ...
```

**Returns:** int: The number of affected properties.

### Example

```python
from groupdocs.metadata import Metadata

with Metadata(input_path) as metadata:
    affected = metadata.sanitize()
    metadata.save(output_path)
    print(f"Removed {affected} properties")
```

### See Also
* class [`PresentationInspectionPackage`](/metadata/python-net/groupdocs.metadata.formats.document/presentationinspectionpackage/)
