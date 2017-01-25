| Field         | Type | Description |
|---------------|------|-------------|
| `_id`         | ObjectID | a unique ID of the wiki page |
| `title`       | string | the title of the wiki page |
| `headings`    | list[Heading] | the list of headings in this page |
| `references`  | list[ObjectID] | list of [[Link]] IDs of references to this page |
| `aliases`     | ??? | *not yet implemented* |

Heading

| Field             | Type | Description |
|-------------------|------|-------------|
| `title`           | string | the title of the heading |
| `text`            | string | the contents of the heading |
| `links`           | list[ObjectID] | the IDs of the links in this heading |
