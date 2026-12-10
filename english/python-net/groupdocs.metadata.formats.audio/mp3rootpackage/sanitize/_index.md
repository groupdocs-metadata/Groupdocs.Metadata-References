---
title: sanitize method
second_title: GroupDocs.Metadata for Python via .NET API References
description: "Removes writable metadata properties from the package."
type: docs
url: /python-net/groupdocs.metadata.formats.audio/mp3rootpackage/sanitize/
is_root: false
weight: 1020
---


## sanitize

Removes writable metadata properties from the package.

```python
def sanitize(self):
    ...
```

**Returns:** The number of affected properties.

### Example

```python
    from groupdocs.metadata import Metadata

    with Metadata("input.mp3") as metadata:
        removed = metadata.sanitize()
        print(f"Removed {removed} properties")
        metadata.save("output.mp3")
    ```

### See Also
* class [`MP3RootPackage`](/metadata/python-net/groupdocs.metadata.formats.audio/mp3rootpackage/)
