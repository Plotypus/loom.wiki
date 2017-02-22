| Field             | Type |Description |
|-------------------|------|------------|
| `_id`             | ObjectID | a unique ID of the user |
| `username`        | string | the username of the user |
| `password_hash`        | string  | the hash of the user's password |
| `name`            | string | the name of the user |
| `email`           | string | the email address of the user |
| `stories`         | list[ [StorySummary](#storysummary) ] | the IDs of stories the user has access to |
| `wikis`           | list[ObjectID] | the IDs of wikis the user has access to |
| `avatar`          | base64-encoded image | the image the user chooses to identify themselves with |
| `bio`             | string | a description of the user |
| `statistics`      | ??? | *not yet implemented* |

## StorySummary

| Field             | Type |Description |
|-------------------|------|------------|
| `story_id`        | ObjectID | the story's object ID |
| `position_context` | context | the user's last known location within this story; `null` if none |