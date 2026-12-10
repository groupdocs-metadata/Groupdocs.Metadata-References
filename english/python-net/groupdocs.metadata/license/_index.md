---
title: License class
second_title: GroupDocs.Metadata for Python via .NET API References
description: "Represents GroupDocs.Metadata license."
type: docs
url: /python-net/groupdocs.metadata/license/
is_root: false
weight: 20
---


## License class

Represents GroupDocs.Metadata license. Apply it once per AppDomain.

The License type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/metadata/python-net/groupdocs.metadata/license/__init__/) | Initializes a new instance of the [`License`](/metadata/python-net/groupdocs.metadata/license/) class. |

### Methods
| Method | Description |
| :- | :- |
| [set_license](/metadata/python-net/groupdocs.metadata/license/set_license/#file_path) | Licenses the component. |
| [set_license](/metadata/python-net/groupdocs.metadata/license/set_license/#stream) | Licenses the component. |

### Example

```python
from groupdocs.metadata import License

# Apply the license before using other Metadata APIs
license = License()
license.set_license("./GroupDocs.Metadata.lic")
```

### Guides
Task guides that use `License`:

* [Quick Start Guide](/metadata/python-net/guides/quick-start-guide/)

### See Also
* module [`groupdocs.metadata`](/metadata/python-net/groupdocs.metadata/)
