---
title: set_license method
second_title: GroupDocs.Metadata for Python via .NET API References
description: "Licenses the component."
type: docs
url: /python-net/groupdocs.metadata/license/set_license/
is_root: false
weight: 1010
---


## set_license {#file_path}

Licenses the component.

Applies a license to enable full functionality of the GroupDocs.Metadata API. The license can be provided either as an absolute file path to a `.lic` file or as a readable binary stream.

```python
def set_license(self, file_path):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| file_path | `str` | The absolute path to a license file. |

### Example

```python
import os
from groupdocs.metadata import License

license_path = os.path.abspath("./GroupDocs.Metadata.lic")
if os.path.exists(license_path):
    # Apply the license before using any other Metadata API
    License().set_license(license_path)
    print("License set successfully.")
else:
    print("License file not found; running in evaluation mode.")
```

## set_license {#stream}

Licenses the component.

```python
def set_license(self, stream):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| stream | `io.RawIOBase` | License stream. |

### Example

```python
    import os
    from groupdocs.metadata import License

    license_path = os.path.abspath("./GroupDocs.Metadata.lic")
    if os.path.exists(license_path):
        # Apply license from a file path
        License().set_license(license_path)

        # Apply license from a binary stream
        with open(license_path, "rb") as stream:
            License().set_license(stream)
    ```

### Aliases

These names call `set_license` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `set_license_file` | `set_license_file(file_path)` |
| `set_license_string` | `set_license_string(file_path)` |
| `set_license_stream` | `set_license_stream(stream)` |
| `set_license_streams` | `set_license_streams(stream)` |

### See Also
* class [`License`](/metadata/python-net/groupdocs.metadata/license/)
