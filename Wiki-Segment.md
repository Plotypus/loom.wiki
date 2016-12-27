| Field                 | Type | Description |
|-----------------------|------|-------------|
| `_id`                 | ObjectID | a unique ID of the wiki segment |
| `title`               | string | the title of the wiki segment |
| `segments`            | list[ObjectID] | the unique IDs of segments belonging to this segment |
| `pages`               | list[ObjectID] | the unique IDs of wiki pages in the segment |
| `template_sections`   | list[ObjectID] | the unique IDs of template sections for categories |
| `statistics`          | ??? | *not yet implemented* |