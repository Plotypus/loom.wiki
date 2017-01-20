| Field                 | Type | Description |
|-----------------------|------|-------------|
| `_id`                 | ObjectID | a unique ID of the wiki segment |
| `title`               | string | the title of the wiki segment |
| `segments`            | list[ObjectID] | the unique IDs of segments belonging to this segment |
| `pages`               | list[ObjectID] | the unique IDs of wiki pages in the segment |
| `template_headings`   | list[Heading] | the template headings for categories |
| `statistics`          | ??? | *not yet implemented* |

Heading

| Field             | Type | Description |
|-------------------|------|-------------|
| `title`           | string | the title of the heading |
| `content`         | List[Paragraph] | the list of paragraphs for the content of this heading |
