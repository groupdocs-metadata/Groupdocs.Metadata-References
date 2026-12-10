---
title: Metered class
second_title: GroupDocs.Metadata for Python via .NET API References
description: "Provides methods to set a metered key."
type: docs
url: /python-net/groupdocs.metadata/metered/
is_root: false
weight: 40
---


## Metered class

Provides methods to set a metered key.

The Metered type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/metadata/python-net/groupdocs.metadata/metered/__init__/) |  |

### Methods
| Method | Description |
| :- | :- |
| [get_consumption_credit](/metadata/python-net/groupdocs.metadata/metered/get_consumption_credit/) | Gets the consumption credit. |
| [get_consumption_quantity](/metadata/python-net/groupdocs.metadata/metered/get_consumption_quantity/) | Gets the consumption file size. |
| [set_metered_key](/metadata/python-net/groupdocs.metadata/metered/set_metered_key/#public_key-private_key) | Sets metered public and private key. |

### Example

```python
from groupdocs.metadata import Metered

def set_metered_license():
    public_key = "*****"  # Your public key
    private_key = "*****"  # Your private key

    # Guard the sample so it doesn't call the API with placeholder keys
    if "*" in public_key or "*" in private_key:
        print("Provide your real metered keys to activate metered licensing.")
        return

    # Activate metered (pay-as-you-go) billing for this process
    Metered().set_metered_key(public_key, private_key)
    print("Metered license set successfully.")


if __name__ == "__main__":
    set_metered_license()
```

### See Also
* module [`groupdocs.metadata`](/metadata/python-net/groupdocs.metadata/)
