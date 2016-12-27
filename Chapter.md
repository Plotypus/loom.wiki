```json
{
  "_id": ObjectId,
  "story_id": ObjectId,
  "head_paragraph": ObjectId,
  "tail_paragraph": ObjectId,
  "preceded_by": ObjectId,
  "succeeded_by": ObjectId,
  "title": "Chapter Twenty",
  "statistics": {...}
}
```

| Field             | Description |
|-------------------|-------------|
| `_id`             | a unique id of the chapter |
| `story_id`        | the unique id of the parent story |
| `head_paragraph`  | the unique id of the chapter's first paragraph |
| `tail_paragraph`  | the unique id of the chapter's last paragraph |
| `preceded_by`     | the unique id of the preceding chapter in the story |
| `succeeded_by`    | the unique id of the succeeding chapter in the story |
| `title`           | the title of the chapter |
| `statistics`      | *not yet implemented* |