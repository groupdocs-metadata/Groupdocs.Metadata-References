---
title: copy_to method
second_title: GroupDocs.Metadata for Python via .NET API References
description: "Copies known metadata properties from the source package to the destination package, recursively updating existing properties and adding missing ones."
type: docs
url: /python-net/groupdocs.metadata/metadata/copy_to/
is_root: false
weight: 1020
---


## copy_to {#metadata}

Copies known metadata properties from the source package to the destination package, recursively updating existing properties and adding missing ones.

If the package types do not match, an error is returned.

```python
def copy_to(self, metadata):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| metadata | `MetadataPackage` | A destination metadata package. |

**Returns:** None.

### Example

```python
from groupdocs.metadata import Metadata

with Metadata("source.docx") as source, Metadata("destination.pptx") as destination:
    # Pass the destination's root package, not the Metadata object
    source.copy_to(destination.get_root_package())
    destination.save("output.pptx")
```

## copy_to {#metadata-tags}

Copy known metadata properties from source package to destination package.

If the package types do not match, an error will be returned.

```python
def copy_to(self, metadata, tags):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| metadata | `MetadataPackage` | A destination metadata package. |
| tags | `List[PropertyTag]` | A list of the tags. |

**Returns:** int: The number of affected properties.

### Example

```python
from groupdocs.metadata import Metadata
from groupdocs.metadata.tagging import Tags

with Metadata("source.docx") as source, Metadata("destination.pptx") as destination:
    # Copy only the properties tagged as the creator or the creation time
    copied = source.copy_to(destination.get_root_package(), [Tags.person.creator, Tags.time.created])
    print(f"Properties copied: {copied}")
    destination.save("output.pptx")
```

### Aliases

These names call `copy_to` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `copy_to_metadata_package` | `copy_to_metadata_package(metadata, tags)`<br>`copy_to_metadata_package(metadata)` |

### See Also
* class [`Metadata`](/metadata/python-net/groupdocs.metadata/metadata/)
