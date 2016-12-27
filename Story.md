```json
{
  "_id": ObjectId,
  "owner": {
    "user_id": ObjectId,
    "publication_name": "Spiderman"
  },
  "wiki_id": ObjectId,
  "collaborators": [ 
    {
      "user_id": ObjectId,
      "publication_name": "J. Jonah Jameson"
    }
  ],
  "title": "Example Story Title",
  "synopsis": "This is an example of a synopsis.",
  "head_chapter": ObjectId,
  "tail_chapter": ObjectId,
  "statistics": {...},
  "settings": {...}
}
```

| Field             | Description |
|-------------------|-------------|
| `_id`             | a unique id of the story |
| `owner`           | the unique id and publication name of the story owner |
| `wiki_id`         | the unique id of the associated wiki |
| `collaborators`   | the ids and publication names of other users with access to the story |
| `title`           | the title of the story |
| `synopsis`        | a brief summary of the story |
| `head_chapter`    | the unique id of the story's first chapter |
| `tail_chapter`    | the unique id of the story's last chapter |
| `chapters`        | ids of the story's chapters |
| `statistics`      | *not yet implemented* |
| `settings`        | *not yet implemented* |