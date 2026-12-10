---
title: PreviewOptions class
second_title: GroupDocs.Metadata for Python via .NET API References
description: "Provides options to set requirements and stream delegates for preview generation."
type: docs
url: /python-net/groupdocs.metadata.options/previewoptions/
is_root: false
weight: 50
---


## PreviewOptions class

Provides options to set requirements and stream delegates for preview generation.

The PreviewOptions type exposes the following members:

### Constructors
| Constructor | Description |
| :- | :- |
| [__init__](/metadata/python-net/groupdocs.metadata.options/previewoptions/__init__/#create_page_stream) | Initializes a new instance of the PreviewOptions class causing the output stream to be closed. |
| [__init__](/metadata/python-net/groupdocs.metadata.options/previewoptions/__init__/#create_page_stream-release_page_stream) | Initializes a new instance of [`PreviewOptions`](/metadata/python-net/groupdocs.metadata.options/previewoptions/) causing the output stream to be returned to the client for further use. |

### Properties
| Property | Description |
| :- | :- |
| [cache_folder](/metadata/python-net/groupdocs.metadata.options/previewoptions/cache_folder/) | The cache folder path. |
| [create_page_stream](/metadata/python-net/groupdocs.metadata.options/previewoptions/create_page_stream/) | The page stream creation delegate. |
| [height](/metadata/python-net/groupdocs.metadata.options/previewoptions/height/) | The page preview height. |
| [max_disk_space_for_cache](/metadata/python-net/groupdocs.metadata.options/previewoptions/max_disk_space_for_cache/) | The maximum available disk space for cache in bytes. |
| [max_memory_for_cache](/metadata/python-net/groupdocs.metadata.options/previewoptions/max_memory_for_cache/) | The maximum available memory for cache in bytes. The default value is 1073741824. |
| [page_numbers](/metadata/python-net/groupdocs.metadata.options/previewoptions/page_numbers/) | The array of page numbers to generate previews. |
| [preview_format](/metadata/python-net/groupdocs.metadata.options/previewoptions/preview_format/) | The preview image format. |
| [release_page_stream](/metadata/python-net/groupdocs.metadata.options/previewoptions/release_page_stream/) | The page preview completion delegate. |
| [resolution](/metadata/python-net/groupdocs.metadata.options/previewoptions/resolution/) | The page preview resolution. |
| [skip_external_resources](/metadata/python-net/groupdocs.metadata.options/previewoptions/skip_external_resources/) | The flag that determines whether external resources are loaded. |
| [whitelisted_resources](/metadata/python-net/groupdocs.metadata.options/previewoptions/whitelisted_resources/) | The external resources that will always be loaded. |
| [width](/metadata/python-net/groupdocs.metadata.options/previewoptions/width/) | The page preview width. |

### See Also
* module [`groupdocs.metadata.options`](/metadata/python-net/groupdocs.metadata.options/)
