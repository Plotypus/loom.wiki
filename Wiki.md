| Field             | Type | Description |
|-------------------|------|-------------|
| `_id`             | ObjectID | a unique ID of the wiki |
| `title`           | string | the title of the wiki |
| `users`           | list[User Description] | the short descriptions of the users who can edit this wiki |
| `summary`         | string | a brief summary of the wiki |
| `segment_id`      | ObjectID | the unique ID of the wiki's recursive segment representation |
| `statistics`      | ??? | *not yet implemented* |
| `settings`        | ??? | *not yet implemented* |

*User Description*

| Field             | Type | Description |
|-------------------|------|-------------|
| `user_id` | ObjectID | the unique ID of a user who can access this wiki |
| `name` | string | the name the user wants to use with regard to this wiki |
| `access_level` | string | a description of the user's privileges within this wiki |