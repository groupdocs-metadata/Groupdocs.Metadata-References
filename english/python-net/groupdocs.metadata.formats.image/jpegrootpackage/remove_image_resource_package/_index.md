---
title: remove_image_resource_package method
second_title: GroupDocs.Metadata for Python via .NET API References
description: "Removes Photoshop Image Resource metadata package."
type: docs
url: /python-net/groupdocs.metadata.formats.image/jpegrootpackage/remove_image_resource_package/
is_root: false
weight: 1020
---


## remove_image_resource_package

Removes Photoshop Image Resource metadata package.

```python
def remove_image_resource_package(self):
    ...
```

### Example

```python
from groupdocs.metadata import Metadata
from groupdocs.metadata.formats.image import JpegRootPackage

with Metadata("irb.jpg") as metadata:
    root = metadata.get_root_package()
    root.remove_image_resource_package()
    metadata.save("output.jpg")
```

### See Also
* class [`JpegRootPackage`](/metadata/python-net/groupdocs.metadata.formats.image/jpegrootpackage/)
