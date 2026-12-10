---
title: sanitize method
second_title: GroupDocs.Metadata for Python via .NET API References
description: "Removes writable metadata properties from the package recursively, affecting all nested packages as well."
type: docs
url: /python-net/groupdocs.metadata.common/rootmetadatapackage/sanitize/
is_root: false
weight: 1010
---


## sanitize

Removes writable metadata properties from the package recursively, affecting all nested packages as well.

Learn more:
- Clean metadata (https://docs.groupdocs.com/metadata/python-net/clean-metadata/)

```python
def sanitize(self):
    ...
```

**Returns:** int: The number of affected properties.

### Example

```python
from groupdocs.metadata import Metadata

with Metadata("input.docx") as metadata:
    removed = metadata.sanitize()
    metadata.save("output.docx")
    print(f"Removed {removed} properties")
```

### See Also
* class [`RootMetadataPackage`](/metadata/python-net/groupdocs.metadata.common/rootmetadatapackage/)
