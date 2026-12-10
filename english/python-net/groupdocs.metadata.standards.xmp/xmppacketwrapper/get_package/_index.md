---
title: get_package method
second_title: GroupDocs.Metadata for Python via .NET API References
description: "Gets the package by namespace URI."
type: docs
url: /python-net/groupdocs.metadata.standards.xmp/xmppacketwrapper/get_package/
is_root: false
weight: 1040
---


## get_package {#namespace_uri}

Gets the package by namespace URI.

```python
def get_package(self, namespace_uri):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| namespace_uri | `str` | Package schema uri. |

**Returns:** Appropriate `XmpPackage` if package found by `namespace_uri`; otherwise None.

| Raises | Description |
| :- | :- |
| `ValueError` | Namespace URI could not be null. |

### Aliases

These names call `get_package` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `get_package_file` | `get_package_file(namespace_uri)` |
| `get_package_string` | `get_package_string(namespace_uri)` |

### See Also
* class [`XmpPacketWrapper`](/metadata/python-net/groupdocs.metadata.standards.xmp/xmppacketwrapper/)
