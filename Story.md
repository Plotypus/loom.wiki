| Field             | Type | Description |
|-------------------|------|-------------|
| `_id`             | ObjectID | a unique ID of the story |
| `title`           | string | the title of the story |
| `wiki_id`         | ObjectID | the unique ID of the associated wiki |
| `users`           | list[User Description] | the short descriptions of the users who can edit this story |
| `summary`         | string | a brief summary of the story |
| `section_id`      | ObjectID | the unique ID of the story's recursive section representation |
| `statistics`      | ??? | *not yet implemented* |
| `settings`        | ??? | *not yet implemented* |

*User Description*

| Field             | Type | Description |
|-------------------|------|-------------|
| `user_id` | ObjectID | the unique ID of a user who can access this story |
| `name` | string | the name the user wants to use with regard to this story |
| `access_level` | string | a description of the user's privileges within this story |