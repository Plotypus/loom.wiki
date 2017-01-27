| Field         | Type | Description |
|---------------|------|-------------|
| `_id` | ObjectID | unique ID for the alias |
| `name` | string | display name for the alias |
| `page_id` | ObjectID | unique ID of [[Page]] the alias refers to |
| `links` | List[ObjectID] | list of [[Links]] that are tied to this Alias |