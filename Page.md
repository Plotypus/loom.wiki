| Field         | Type | Description |
|---------------|------|-------------|
| `_id`         | ObjectID | a unique ID of the wiki page |
| `title`       | string | the title of the wiki page |
| `headings`    | list[ObjectID] | the list of headings in this page |
| `references`  | ??? | *not yet implemented* |
| `aliases`     | ??? | *not yet implemented* |

Heading

| Field             | Type | Description |
|-------------------|------|-------------|
| `title`           | string | the title of the heading |
| `content`         | List[Paragraph] | the list of paragraphs for the content of this heading |

Paragraph

| Field             | Type | Description |
|-------------------|------|-------------|
| `text`            | string | the contents of the paragraph |
| `statistics`      | ??? | *not yet implemented* |