| Field             | Type | Description |
|-------------------|------|-------------|
| `_id`             | ObjectID | a unique ID of the section |
| `title`           | string | the title of the section |
| `content`      | List[Paragraph] | the list of paragraphs which go in this section before all the sub-sections |
| `preceding_subsections`    | List[ObjectIDs] | the unique IDs of the subsections inside this section, which must come before all other subsections |
| `inner_subsections`        | List[ObjectIDs] | the unique IDs of the subsections inside this section |
| `succeeding_subsections`   | List[ObjectIDs] | the unique IDs of the subsections inside this section, which must come after all other subsections |
| `links` | List[Link Info] | list of links in each paragraph (runs parallel to the list of paragraphs) |
| `statistics`      | ??? | *not yet implemented* |

## Paragraph

| Field             | Type | Description |
|-------------------|------|-------------|
| `_id`             | ObjectID | unique ID for the paragraph |
| `text`            | string | the contents of the paragraph |
| `statistics`      | ??? | *not yet implemented* |

## Link Info

| Field             | Type | Description |
|-------------------|------|-------------|
| `paragraph_id`             | ObjectID | unique ID for the paragraph the links belong to|
| `links` | List[ObjectID] | unique IDs of the links in the paragraph |