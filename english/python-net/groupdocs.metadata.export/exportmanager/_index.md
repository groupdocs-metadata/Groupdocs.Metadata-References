---
title: ExportManager class
second_title: GroupDocs.Metadata for Python via .NET API References
description: "Provides a set of methods allowing the user to export metadata properties to various formats."
type: docs
url: /python-net/groupdocs.metadata.export/exportmanager/
is_root: false
weight: 40
---


## ExportManager class

Provides a set of methods allowing the user to export metadata properties to various formats.

The ExportManager type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/metadata/python-net/groupdocs.metadata.export/exportmanager/__init__/#properties) | Initializes a new instance of the [`ExportManager`](/metadata/python-net/groupdocs.metadata.export/exportmanager/) class. |

### Methods
| Method | Description |
| :- | :- |
| [export](/metadata/python-net/groupdocs.metadata.export/exportmanager/export/#file_path-format-export_options) | Exports the metadata properties to a file. |
| [export](/metadata/python-net/groupdocs.metadata.export/exportmanager/export/#document-format-export_options) | Exports the metadata properties to a stream. |
| [export](/metadata/python-net/groupdocs.metadata.export/exportmanager/export/#file_path-format) | Exports the metadata properties to a file. |
| [export](/metadata/python-net/groupdocs.metadata.export/exportmanager/export/#document-format) | Exports the metadata properties to a stream. |

### Example

```python
from groupdocs.metadata import Metadata
from groupdocs.metadata.export import ExportManager, ExportFormat


def exporting_metadata_properties():
    with Metadata("input.pdf") as metadata:
        # Collect the whole metadata tree as a list of properties
        properties = list(metadata.find_properties(lambda p: True))

        # Export them to an Excel workbook
        ExportManager(properties).export("export.xlsx", ExportFormat.XLSX)
        print(f"Exported {len(properties)} properties to export.xlsx")


if __name__ == "__main__":
    exporting_metadata_properties()
```

### See Also
* module [`groupdocs.metadata.export`](/metadata/python-net/groupdocs.metadata.export/)
