---
title: find_properties method
second_title: GroupDocs.Metadata for Python via .NET API References
description: "Finds the metadata properties satisfying the specified predicate, searching recursively through all nested packages."
type: docs
url: /python-net/groupdocs.metadata.common/metadatapackage/find_properties/
is_root: false
weight: 1030
---


## find_properties {#predicate}

Finds the metadata properties satisfying the specified predicate, searching recursively through all nested packages.

Learn more:
- Extracting metadata (https://docs.groupdocs.com/metadata/python-net/extracting-metadata/)

```python
def find_properties(self, predicate):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| predicate | `Func[MetadataProperty, bool]` | A function that tests each metadata property for a condition. |

**Returns:** Iterable[MetadataProperty]: An iterable containing properties from the package that satisfy the condition.

### Example

```python
from groupdocs.metadata import Metadata

def count_properties(file_path):
    with Metadata(file_path) as metadata:
        remaining = 0
        for prop in metadata.find_properties(lambda p: True):
            print(f"{prop.name}={prop.value}")
            remaining += 1
        return remaining
```

### Aliases

These names call `find_properties` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `find_properties_func` | `find_properties_func(predicate)` |

### See Also
* class [`MetadataPackage`](/metadata/python-net/groupdocs.metadata.common/metadatapackage/)
