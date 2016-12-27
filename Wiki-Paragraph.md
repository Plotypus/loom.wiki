```json
{
  "_id": ObjectId,
  "preceded_by": ObjectId,
  "succeeded_by": ObjectId,
  "text": "It was the best of times, it was the worst of times..."
}
```

| Field             | Description |
|-------------------|-------------|
| `_id`             | a unique id of the wiki page |
| `text`            | the contents of the paragraph |
| `preceded_by`     | the unique id of the preceding paragraph in the section |
| `succeeded_by`    | the unique id of the succeeding paragraph in the section |