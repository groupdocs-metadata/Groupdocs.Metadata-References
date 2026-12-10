---
title: set_properties method
second_title: GroupDocs.Metadata for Python via .NET API References
description: "Sets known metadata properties satisfying the specified predicate."
type: docs
url: /python-net/groupdocs.metadata/metadata/set_properties/
is_root: false
weight: 1110
---


## set_properties {#predicate-value}

Sets known metadata properties satisfying the specified predicate.

The operation is recursive, affecting all nested packages as well. This method combines the functionality of [`Metadata.AddProperties`](/metadata/python-net/groupdocs.metadata/metadata/add_properties/) and [`Metadata.UpdateProperties`](/metadata/python-net/groupdocs.metadata/metadata/update_properties/). If an existing property satisfies the predicate, its value is updated; if a known property that satisfies the predicate is missing, it is added to the package.

GroupDocs.Metadata implicitly checks the type of each filtered property. It's impossible to set a property with a value having an inappropriate type.

- Set metadata properties: https://docs.groupdocs.com/metadata/python-net/set-metadata-properties/

```python
def set_properties(self, predicate, value):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| predicate | `Func[MetadataProperty, bool]` | Callable[[MetadataProperty], bool] – A function to test each metadata property for a condition. |
| value | `PropertyValue` | PropertyValue – A new value for the filtered properties. |

**Returns:** int – The number of affected properties.

### Example

```python
from datetime import datetime

from groupdocs.metadata import Metadata
from groupdocs.metadata.common import PropertyValue
from groupdocs.metadata.tagging import Tags


def set_metadata_properties():
    with Metadata("input.vsdx") as metadata:
        # The value to write into every matching property
        property_value = PropertyValue(datetime.now())
        # set_properties = add-or-update: the predicate selects the
        # "created" and "modified" date/time properties across all packages
        affected = metadata.set_properties(
            lambda p: Tags.time.created in list(p.tags)
            or Tags.time.modified in list(p.tags),
            property_value,
        )
        print(f"Properties set: {affected}")
        # Persist the changes to a new file
        metadata.save("output.vsdx")
```

### Aliases

These names call `set_properties` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `set_properties_func` | `set_properties_func(predicate, value)` |

### See Also
* class [`Metadata`](/metadata/python-net/groupdocs.metadata/metadata/)
