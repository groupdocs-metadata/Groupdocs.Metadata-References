---
title: update_properties method
second_title: GroupDocs.Metadata for Python via .NET API References
description: "Updates known metadata properties satisfying the specified predicate, recursively affecting all nested packages."
type: docs
url: /python-net/groupdocs.metadata/metadata/update_properties/
is_root: false
weight: 1120
---


## update_properties {#predicate-value}

Updates known metadata properties satisfying the specified predicate, recursively affecting all nested packages.

Please note that GroupDocs.Metadata implicitly checks the type of each filtered property. It's impossible to update a property with a value having an inappropriate type.

```python
def update_properties(self, predicate, value):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| predicate | `Func[MetadataProperty, bool]` | A callable that receives a metadata property and returns ``True`` if the property should be updated. |
| value | `PropertyValue` | A new value for the filtered properties (e.g., an instance of ``PropertyValue``). |

**Returns:** int: The number of affected properties.

### Example

```python
from datetime import datetime, timedelta
from groupdocs.metadata import Metadata
from groupdocs.metadata.common import PropertyValue
from groupdocs.metadata.tagging import Tags

three_days_ago = datetime.now() - timedelta(days=3)
today = datetime.now()

with Metadata("input.xlsx") as metadata:
    if metadata.file_format != "Unknown" and not metadata.get_document_info().is_encrypted:
        affected = metadata.update_properties(
            lambda p: Tags.time.created in p.tags
            and p.value.type == "DateTime"
            and p.value.to_struct(datetime) < three_days_ago,
            PropertyValue(today),
        )
        print(f"Affected properties: {affected}")
        metadata.save("output.xlsx")
```

### Aliases

These names call `update_properties` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `update_properties_func` | `update_properties_func(predicate, value)` |

### See Also
* class [`Metadata`](/metadata/python-net/groupdocs.metadata/metadata/)
