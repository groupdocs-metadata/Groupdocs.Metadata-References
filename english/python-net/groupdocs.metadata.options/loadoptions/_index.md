---
title: LoadOptions class
second_title: GroupDocs.Metadata for Python via .NET API References
description: "Allows a developer to specify additional options (such as a password) when loading a file."
type: docs
url: /python-net/groupdocs.metadata.options/loadoptions/
is_root: false
weight: 30
---


## LoadOptions class

Allows a developer to specify additional options (such as a password) when loading a file.

Learn more

- Load from a local disk: https://docs.groupdocs.com/metadata/python-net/load-from-a-local-disk/
- Load from a stream: https://docs.groupdocs.com/metadata/python-net/load-from-a-stream/
- Load a file of a specific format: https://docs.groupdocs.com/metadata/python-net/load-a-file-of-a-specific-format/
- Load a password-protected document: https://docs.groupdocs.com/metadata/python-net/load-a-password-protected-document/

The LoadOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/metadata/python-net/groupdocs.metadata.options/loadoptions/__init__/) | Initializes a new instance of the [`LoadOptions`](/metadata/python-net/groupdocs.metadata.options/loadoptions/) class. |
| [__init__](/metadata/python-net/groupdocs.metadata.options/loadoptions/__init__/#file_format) | Initializes a new instance of the [`LoadOptions`](/metadata/python-net/groupdocs.metadata.options/loadoptions/) class. |

### Properties
| Property | Description |
| :- | :- |
| [file_format](/metadata/python-net/groupdocs.metadata.options/loadoptions/file_format/) | The exact type of the file that is to be loaded. The default value is `FileFormat.unknown`, which means that the type should be detected automatically. |
| [password](/metadata/python-net/groupdocs.metadata.options/loadoptions/password/) | The password used to open an encrypted document. |
| [skip_external_resources](/metadata/python-net/groupdocs.metadata.options/loadoptions/skip_external_resources/) | The property controls loading of external resources; when set to True, external resources are not loaded except those listed in [`LoadOptions.whitelisted_resources`](/metadata/python-net/groupdocs.metadata.options/loadoptions/whitelisted_resources/). |
| [whitelisted_resources](/metadata/python-net/groupdocs.metadata.options/loadoptions/whitelisted_resources/) | The external resources that will always be loaded. |

### Example

```python
from groupdocs.metadata import Metadata
from groupdocs.metadata.common import FileFormat
from groupdocs.metadata.options import LoadOptions

def load_password_protected_document():
    # Specify the password for a protected file
    load_options = LoadOptions()
    load_options.password = "123"

    with Metadata("protected.docx", load_options) as metadata:
        print(f"Opened protected {metadata.file_format} document")

def load_file_of_specific_format():
    # Explicitly set the file format to avoid detection overhead
    load_options = LoadOptions(FileFormat.SPREADSHEET)

    with Metadata("input.xlsx", load_options) as metadata:
        root = metadata.get_root_package()
        print(f"Author: {root.document_properties.author}")

if __name__ == "__main__":
    load_password_protected_document()
    load_file_of_specific_format()
```

### See Also
* module [`groupdocs.metadata.options`](/metadata/python-net/groupdocs.metadata.options/)
