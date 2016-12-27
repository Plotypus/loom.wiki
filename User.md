```json
{
  "_id": ObjectId,
  "username": "example_username",
  "password": "...",
  "name": "John Doe",
  "email": "johndoe@email.com",
  "pen_name": "",
  "stories": [ ObjectId ],
  "wikis": [ ObjectId ],
  "avatar": {...},
  "bio": {...},
  "preferences": {...},
  "statistics": {...}
}
```

| Field             | Description |
|-------------------|-------------|
| `_id`             | a unique id of the user |
| `username`        | the username of the user |
| `password`        | the salted hash of user's password |
| `name`            | the name of the user |
| `email`           | the email address of the user |
| `pen_name`        | the desired pen name of the user |
| `stories`         | the ids of stories the user has access to (*) |
| `wikis`           | the ids of wikis the user has access to (*) |
| `avatar`          | *not yet implemented* |
| `bio`             | *not yet implemented* |
| `preferences`     | *not yet implemented* |
| `statistics`      | *not yet implemented* |