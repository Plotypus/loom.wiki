| Field         | Type | Description |
|---------------|------|-------------|
| `_id`         | ObjectID | a unique ID of the wiki page |
| `title`       | string | the title of the wiki page |
| `headings`    | list[Heading] | the list of headings in this page |
| `references`  | list[Reference] | list of reference objects for the page |
| `aliases`     | list[Alias-Info] | list of [[Alias]] and its metadata for this page |

Heading

| Field             | Type | Description |
|-------------------|------|-------------|
| `title`           | string | the title of the heading |
| `text`            | string | the contents of the heading |

Reference

| Field             | Type | Description |
|-------------------|------|-------------|
| `link_id` | ObjectID | unique ID of the [[Link]] this reference ties to |
| `context` | [[Context]] | context for displaying a wiki reference |

Alias-Info

| Field             | Type | Description |
|-------------------|------|-------------|
| `alias_id` | ObjectID | unique ID of the [[Alias]] |
| `name` | string | the display name for the [[Alias]] |

