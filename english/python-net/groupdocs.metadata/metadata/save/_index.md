---
title: save method
second_title: GroupDocs.Metadata for Python via .NET API References
description: "Saves all changes made in the loaded document."
type: docs
url: /python-net/groupdocs.metadata/metadata/save/
is_root: false
weight: 1100
---


## save

Saves all changes made in the loaded document.

Learn more

- [Save a modified file to the original source](https://docs.groupdocs.com/metadata/python-net/save-a-modified-file-to-the-original-source/)
- [Save a modified file to a specified location](https://docs.groupdocs.com/metadata/python-net/save-a-modified-file-to-a-specified-location/)
- [Save a modified file to a stream](https://docs.groupdocs.com/metadata/python-net/save-a-modified-file-to-a-stream/)

```python
def save(self):
    ...
```

## save {#document}

Saves the document content into a stream.

Learn more
- Save a modified file to the original source: https://docs.groupdocs.com/metadata/python-net/save-a-modified-file-to-the-original-source/
- Save a modified file to a specified location: https://docs.groupdocs.com/metadata/python-net/save-a-modified-file-to-a-specified-location/
- Save a modified file to a stream: https://docs.groupdocs.com/metadata/python-net/save-a-modified-file-to-a-stream/

```python
def save(self, document):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| document | `io.RawIOBase` | An output stream for the document. |

### Example

```python
import io
from groupdocs.metadata import Metadata

stream = io.BytesIO()
with Metadata("input.png") as metadata:
    metadata.sanitize()
    metadata.save(stream)

# The stream holds the cleaned file
with open("output.png", "wb") as f:
    f.write(stream.getvalue())
```

## save {#file_path}

Saves the document content to the specified file.

Learn more

- Save a modified file to the original source (https://docs.groupdocs.com/metadata/python-net/save-a-modified-file-to-the-original-source/)
- Save a modified file to a specified location (https://docs.groupdocs.com/metadata/python-net/save-a-modified-file-to-a-specified-location/)
- Save a modified file to a stream (https://docs.groupdocs.com/metadata/python-net/save-a-modified-file-to-a-stream/)

```python
def save(self, file_path):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | The full name of the output file. |

### Example

```python
from groupdocs.metadata import Metadata

with Metadata("input.jpg") as metadata:
    # Edit or remove metadata here
    metadata.save("output.jpg")
```

### Aliases

These names call `save` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `save_stream` | `save_stream(document)` |
| `save_streams` | `save_streams(document)` |
| `save_file` | `save_file(file_path)` |
| `save_string` | `save_string(file_path)` |

### See Also
* class [`Metadata`](/metadata/python-net/groupdocs.metadata/metadata/)
