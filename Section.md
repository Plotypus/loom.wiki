| Field             | Type | Description |
|-------------------|------|-------------|
| `_id`             | ObjectID | a unique ID of the section |
| `title`           | string | the title of the section |
| `content_id`      | ObjectID | the unique ID of the list of paragraphs which go in this section before all the sub-sections |
| `pre_sections`    | list[ObjectIDs] | the unique IDs of the sections inside this section, which must come before all other sections |
| `sections`        | list[ObjectIDs] | the unique IDs of the sections inside this section |
| `post_sections`   | list[ObjectIDs] | the unique IDs of the sections inside this section, which must come after all other sections |
| `statistics`      | ??? | *not yet implemented* |