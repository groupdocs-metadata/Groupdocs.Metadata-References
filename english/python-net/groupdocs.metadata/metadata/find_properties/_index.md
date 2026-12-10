---
title: find_properties method
second_title: GroupDocs.Metadata for Python via .NET API References
description: "Finds metadata properties that satisfy the specified predicate, searching recursively through all nested packages."
type: docs
url: /python-net/groupdocs.metadata/metadata/find_properties/
is_root: false
weight: 1040
---


## find_properties {#predicate}

Finds metadata properties that satisfy the specified predicate, searching recursively through all nested packages.

Learn more

- More examples demonstrating usages of this method: Extracting metadata

```python
def find_properties(self, predicate):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| predicate | `Func[MetadataProperty, bool]` | A function to test each metadata property for a condition. |

**Returns:** An iterable of metadata properties from the package that satisfy the condition.

### Example

```python
from groupdocs.metadata import Metadata
from groupdocs.metadata.tagging import Tags

with Metadata("input.pptx") as metadata:
    # Properties tagged as the last editor or the modification time
    properties = metadata.find_properties(
        lambda p: Tags.person.editor in list(p.tags) or Tags.time.modified in list(p.tags)
    )
    for prop in properties:
        print(f"{prop.name} = {prop.value}")
```

### Aliases

These names call `find_properties` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `find_properties_func` | `find_properties_func(predicate)` |

### See Also
* class [`Metadata`](/metadata/python-net/groupdocs.metadata/metadata/)
