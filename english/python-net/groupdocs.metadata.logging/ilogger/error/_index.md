---
title: error method
second_title: GroupDocs.Metadata for Python via .NET API References
description: "Writes an error log message; error log messages provide information about unrecoverable events in the application flow."
type: docs
url: /python-net/groupdocs.metadata.logging/ilogger/error/
is_root: false
weight: 1010
---


## error {#message-exception}

Writes an error log message; error log messages provide information about unrecoverable events in the application flow.

```python
def error(self, message, exception):
    ...
```

| Parameter | Type | Description |
| :- | :- | :- |
| message | `str` | The error message. |
| exception | `Exception` | The exception. |

### Aliases

These names call `error` too, limited to the overloads listed.

| Alias | Accepts |
| :- | :- |
| `error_file` | `error_file(message, exception)` |
| `error_string` | `error_string(message, exception)` |

### See Also
* class [`ILogger`](/metadata/python-net/groupdocs.metadata.logging/ilogger/)
