---
title: skip_external_resources property
second_title: GroupDocs.Metadata for Python via .NET API References
description: "The flag that determines whether external resources are loaded."
type: docs
url: /python-net/groupdocs.metadata.options/previewoptions/skip_external_resources/
is_root: false
weight: 2100
---


## skip_external_resources property

The flag that determines whether external resources are loaded.

If True, all external resources will not be loaded except those in [`LoadOptions.whitelisted_resources`](/metadata/python-net/groupdocs.metadata.options/loadoptions/whitelisted_resources/) list. Default: True.

### Definition:
```python
@property
def skip_external_resources(self):
    ...
@skip_external_resources.setter
def skip_external_resources(self, value):
    ...
```

### See Also
* class [`PreviewOptions`](/metadata/python-net/groupdocs.metadata.options/previewoptions/)
