---
title: Metadata class
second_title: GroupDocs.Metadata for Python via .NET API References
description: "The main class to access metadata in all supported formats."
type: docs
url: /python-net/groupdocs.metadata/metadata/
is_root: false
weight: 30
---


## Metadata class

The main class to access metadata in all supported formats.

The Metadata type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/metadata/python-net/groupdocs.metadata/metadata/__init__/#file_path) | Initializes a new [`Metadata`](/metadata/python-net/groupdocs.metadata/metadata/) instance. |
| [__init__](/metadata/python-net/groupdocs.metadata/metadata/__init__/#document) | Initializes a new instance of the [`Metadata`](/metadata/python-net/groupdocs.metadata/metadata/) class. |
| [__init__](/metadata/python-net/groupdocs.metadata/metadata/__init__/#file_path-load_options) | Initializes a new [`Metadata`](/metadata/python-net/groupdocs.metadata/metadata/) instance. |
| [__init__](/metadata/python-net/groupdocs.metadata/metadata/__init__/#document-load_options) | Initializes a new instance of the [`Metadata`](/metadata/python-net/groupdocs.metadata/metadata/) class. |
| [__init__](/metadata/python-net/groupdocs.metadata/metadata/__init__/#uri) | Initializes a new instance of the [`Metadata`](/metadata/python-net/groupdocs.metadata/metadata/) class. |
| [__init__](/metadata/python-net/groupdocs.metadata/metadata/__init__/#uri-load_options) | Initializes a new instance of the Metadata class. |

### Methods
| Method | Description |
| :- | :- |
| [add_properties](/metadata/python-net/groupdocs.metadata/metadata/add_properties/#predicate-value) | Adds known metadata properties satisfying the specified predicate. The operation is recursive so it affects all nested packages as well. |
| [copy_to](/metadata/python-net/groupdocs.metadata/metadata/copy_to/#metadata) | Copies known metadata properties from the source package to the destination package, recursively updating existing properties and adding missing ones. |
| [copy_to](/metadata/python-net/groupdocs.metadata/metadata/copy_to/#metadata-tags) | Copy known metadata properties from source package to destination package. |
| [dispose](/metadata/python-net/groupdocs.metadata/metadata/dispose/) | Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. |
| [find_properties](/metadata/python-net/groupdocs.metadata/metadata/find_properties/#predicate) | Finds metadata properties that satisfy the specified predicate, searching recursively through all nested packages. |
| [generate_preview](/metadata/python-net/groupdocs.metadata/metadata/generate_preview/#preview_options) | Creates preview images for specified pages. |
| [get_document_info](/metadata/python-net/groupdocs.metadata/metadata/get_document_info/) | Retrieves common information about the loaded document. |
| [get_root_package](/metadata/python-net/groupdocs.metadata/metadata/get_root_package/) | Gets the root package providing access to all metadata properties extracted from the file. |
| [remove_properties](/metadata/python-net/groupdocs.metadata/metadata/remove_properties/#predicate) | Removes metadata properties satisfying the specified predicate. |
| [sanitize](/metadata/python-net/groupdocs.metadata/metadata/sanitize/) | Removes writable metadata properties from all detected packages, or whole packages if possible, recursively affecting nested packages. |
| [save](/metadata/python-net/groupdocs.metadata/metadata/save/) | Saves all changes made in the loaded document. |
| [save](/metadata/python-net/groupdocs.metadata/metadata/save/#document) | Saves the document content into a stream. |
| [save](/metadata/python-net/groupdocs.metadata/metadata/save/#file_path) | Saves the document content to the specified file. |
| [set_properties](/metadata/python-net/groupdocs.metadata/metadata/set_properties/#predicate-value) | Sets known metadata properties satisfying the specified predicate. |
| [update_properties](/metadata/python-net/groupdocs.metadata/metadata/update_properties/#predicate-value) | Updates known metadata properties satisfying the specified predicate, recursively affecting all nested packages. |

### Properties
| Property | Description |
| :- | :- |
| [file_format](/metadata/python-net/groupdocs.metadata/metadata/file_format/) | The type of the loaded file if recognized; otherwise, `GroupDocs.Metadata.FileFormat.Unknown`. |

### Example

```python
from groupdocs.metadata import Metadata

with Metadata("input.docx") as metadata:
    removed = metadata.sanitize()
    metadata.save("output.docx")
    print(f"Properties removed: {removed}")
```

### Guides
Task guides that use `Metadata`:

* [Quick Start Guide](/metadata/python-net/guides/quick-start-guide/)
* [Get document info](/metadata/python-net/guides/get-document-info/)
* [Find metadata properties](/metadata/python-net/guides/find-metadata-properties/)
* [Set metadata properties](/metadata/python-net/guides/set-metadata-properties/)
* [Remove metadata properties](/metadata/python-net/guides/remove-metadata-properties/)
* [Clean metadata](/metadata/python-net/guides/clean-metadata/)

### See Also
* module [`groupdocs.metadata`](/metadata/python-net/groupdocs.metadata/)
