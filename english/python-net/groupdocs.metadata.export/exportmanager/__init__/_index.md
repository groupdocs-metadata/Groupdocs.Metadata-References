---
title: __init__ constructor
second_title: GroupDocs.Metadata for Python via .NET API References
description: "Initializes a new instance of the ExportManager class."
type: docs
url: /python-net/groupdocs.metadata.export/exportmanager/__init__/
is_root: false
weight: 10
---


## __init__ {#properties}

Initializes a new instance of the [`ExportManager`](/metadata/python-net/groupdocs.metadata.export/exportmanager/) class.

```python
def __init__(self, properties):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| properties | `Iterable[MetadataProperty]` | A collection of metadata properties to be exported. |

### Example

```python
from groupdocs.metadata import Metadata
from groupdocs.metadata.export import ExportManager, ExportFormat

with Metadata("input.pdf") as metadata:
    # Collect the whole metadata tree as a list of properties
    properties = list(metadata.find_properties(lambda p: True))

    # Export them to an Excel workbook
    ExportManager(properties).export("export.xlsx", ExportFormat.XLSX)
```

### See Also
* class [`ExportManager`](/metadata/python-net/groupdocs.metadata.export/exportmanager/)
