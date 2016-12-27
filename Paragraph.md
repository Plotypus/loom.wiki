```json
{
  "_id": ObjectId,
  "chapter_id": ObjectId,
  "preceded_by": ObjectId,
  "succeeded_by": ObjectId,
  "text": "For as long as I could remember, ...",
  "statistics": {...}
}
```

| Field             | Description |
|-------------------|-------------|
| `_id`             | a unique id of the paragraph |
| `chapter_id`      | the unique id of the parent chapter |
| `preceded_by`     | the unique id of the preceding paragraph in the chapter |
| `succeeded_by`    | the unique id of the succeeding paragraph in the chapter |
| `text`            | the contents of the paragraph |
| `statistics`      | *not yet implemented* |