---
title: get_hash_code method
second_title: GroupDocs.Metadata for Python via .NET API References
description: "Returns a hash code for the specified object."
type: docs
url: /python-net/groupdocs.metadata.common/metadatapropertyequalitycomparer/get_hash_code/
is_root: false
weight: 1020
---


## get_hash_code {#obj}

Returns a hash code for the specified object.

```python
def get_hash_code(self, obj):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| obj | `MetadataProperty` | The metadata property for which a hash code is to be returned. |

**Returns:** int: A hash code for the specified object.

| Raises | Description |
| :- | :- |
| `ValueError` | The type of `obj` is a reference type and `obj` is None. |

### Aliases

These names call `get_hash_code` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `get_hash_code_metadata_property` | `get_hash_code_metadata_property(obj)` |

### See Also
* class [`MetadataPropertyEqualityComparer`](/metadata/python-net/groupdocs.metadata.common/metadatapropertyequalitycomparer/)
