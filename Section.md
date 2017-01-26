| Field             | Type | Description |
|-------------------|------|-------------|
| `_id`             | ObjectID | a unique ID of the section |
| `title`           | string | the title of the section |
| `content`      | List[Paragraph] | the list of paragraphs which go in this section before all the sub-sections |
| `preceding_subsections`    | list[ObjectIDs] | the unique IDs of the subsections inside this section, which must come before all other subsections |
| `inner_subsections`        | list[ObjectIDs] | the unique IDs of the subsections inside this section |
| `succeeding_subsections`   | list[ObjectIDs] | the unique IDs of the subsections inside this section, which must come after all other subsections |
| `statistics`      | ??? | *not yet implemented* |

## Paragraph

| Field             | Type | Description |
|-------------------|------|-------------|
| `key`             | string | represents order relative to other paragraphs |
| `text`            | string | the contents of the paragraph |
| `statistics`      | ??? | *not yet implemented* |