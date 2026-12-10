---
title: update_document_statistics method
second_title: GroupDocs.Metadata for Python via .NET API References
description: "Recalculates count of pages, paragraphs, words, lines, characters in the document and updates appropriate metadata packages."
type: docs
url: /python-net/groupdocs.metadata.formats.document/wordprocessingrootpackage/update_document_statistics/
is_root: false
weight: 1010
---


## update_document_statistics

Recalculates count of pages, paragraphs, words, lines, characters in the document and updates appropriate metadata packages.

```python
def update_document_statistics(self):
    ...
```

### Example

```python
from groupdocs.metadata import Metadata
from groupdocs.metadata.formats.document import WordProcessingRootPackage

with Metadata("input.doc") as metadata:
    root = metadata.get_root_package()
    root.update_document_statistics()
    metadata.save("output.doc")
```

### See Also
* class [`WordProcessingRootPackage`](/metadata/python-net/groupdocs.metadata.formats.document/wordprocessingrootpackage/)
