---
title: detect_barcode_types method
second_title: GroupDocs.Metadata for Python via .NET API References
description: "Extracts the types of the barcodes presented in the image."
type: docs
url: /python-net/groupdocs.metadata.formats.image/jpegrootpackage/detect_barcode_types/
is_root: false
weight: 1010
---


## detect_barcode_types

Extracts the types of the barcodes presented in the image.

```python
def detect_barcode_types(self):
    ...
```

**Returns:** list: An array of barcode types.

### Example

```python
from groupdocs.metadata import Metadata
from groupdocs.metadata.formats.image import JpegRootPackage

with Metadata("barcodes.jpg") as metadata:
    root = metadata.get_root_package()
    barcode_types = root.detect_barcode_types()
    for barcode_type in barcode_types:
        print(barcode_type)
```

### See Also
* class [`JpegRootPackage`](/metadata/python-net/groupdocs.metadata.formats.image/jpegrootpackage/)
