---
title: Tags class
second_title: GroupDocs.Metadata for Python via .NET API References
description: "Provides various sets of tags that mark the most important metadata properties, enabling discovery and update across different packages, standards, and file formats."
type: docs
url: /python-net/groupdocs.metadata.tagging/tags/
is_root: false
weight: 100
---


## Tags class

Provides various sets of tags that mark the most important metadata properties, enabling discovery and update across different packages, standards, and file formats.

The Tags type exposes the following members:

### Fields
| Field | Description |
| :- | :- |
| [PERSON](/metadata/python-net/groupdocs.metadata.tagging/tags/person/) | Gets a set of tags that mark metadata properties holding information about the people contributed to file or intellectual content creation. These tags can help you to find the document creator, editor or even the client for whom the work was performed. Despite the name of the category some metadata properties marked with the tags can contain a company name rather than a person's name. |
| [TOOL](/metadata/python-net/groupdocs.metadata.tagging/tags/tool/) | Gets the tags intended to mark metadata properties related to the tools (software and hardware) that were used to create a file. |
| [TIME](/metadata/python-net/groupdocs.metadata.tagging/tags/time/) | Gets a set of tags that mark metadata properties used to describe the lifecycle of a file. The tags deal with time points when a file or intellectual content was created, edited, printed, etc. |
| [CONTENT](/metadata/python-net/groupdocs.metadata.tagging/tags/content/) | Gets the tags that are attached to metadata properties describing the content of a file. The tags are useful to find out the content language, type (genre), subject, rating, etc. |
| [PROPERTY_TYPE](/metadata/python-net/groupdocs.metadata.tagging/tags/property_type/) | Gets a set of tags that bear additional information about the type of a property rather than about its purpose. Using these tags you can detect metadata properties that contain URL links to external resources, properties describing fonts, colors, geolocation and so on. |
| [DOCUMENT](/metadata/python-net/groupdocs.metadata.tagging/tags/document/) | Gets a set of tags that are applied to document-specific properties only. The tags can be useful to determine from which part of an office document a property was extracted. |
| [ORIGIN](/metadata/python-net/groupdocs.metadata.tagging/tags/origin/) | Gets the tags that help a user to determine the origin of a file (e.g. template or another source). |
| [CORPORATE](/metadata/python-net/groupdocs.metadata.tagging/tags/corporate/) | Gets a set of tags intended to mark metadata properties related to a company that participated in file creation. |
| [LEGAL](/metadata/python-net/groupdocs.metadata.tagging/tags/legal/) | Gets a set of tags that are attached to metadata properties holding information about the owners of the file content and the rules under which the content can be used. |

### Example

```python
from groupdocs.metadata import Metadata
from groupdocs.metadata.tagging import Tags

with Metadata("input.pptx") as metadata:
    # Find properties tagged as the last editor or modified date/time
    props = metadata.find_properties(
        lambda p: Tags.person.editor in list(p.tags) or
                  Tags.time.modified in list(p.tags)
    )
    for prop in props:
        print(f"{prop.name}: {prop.value}")
```

### Guides
Task guides that use `Tags`:

* [Find metadata properties](/metadata/python-net/guides/find-metadata-properties/)
* [Set metadata properties](/metadata/python-net/guides/set-metadata-properties/)
* [Remove metadata properties](/metadata/python-net/guides/remove-metadata-properties/)

### See Also
* module [`groupdocs.metadata.tagging`](/metadata/python-net/groupdocs.metadata.tagging/)
