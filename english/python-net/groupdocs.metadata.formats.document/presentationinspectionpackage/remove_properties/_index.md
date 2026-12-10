---
title: remove_properties method
second_title: GroupDocs.Metadata for Python via .NET API References
description: "Removes metadata properties satisfying the specified predicate."
type: docs
url: /python-net/groupdocs.metadata.formats.document/presentationinspectionpackage/remove_properties/
is_root: false
weight: 1030
---


## remove_properties {#predicate}

Removes metadata properties satisfying the specified predicate.

```python
def remove_properties(self, predicate):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| predicate | `Func[MetadataProperty, bool]` | A callable that tests each metadata property and returns True for properties to be removed. |

**Returns:** int: The number of properties that were removed.

### Example

```python
from groupdocs.metadata import Metadata

with Metadata("input.pptx") as metadata:
    removed = metadata.remove_properties(
        lambda p: p.name is not None and (
            "Revision" in p.name or
            "LastPrinted" in p.name
        )
    )
    print(f"Removed {removed} properties")
    metadata.save("output.pptx")
```

### Aliases

These names call `remove_properties` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `remove_properties_func` | `remove_properties_func(predicate)` |

### See Also
* class [`PresentationInspectionPackage`](/metadata/python-net/groupdocs.metadata.formats.document/presentationinspectionpackage/)
