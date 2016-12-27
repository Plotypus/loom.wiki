```json
{
  "_id": ObjectId,
  "title": "Background",
  "head_paragraph": ObjectId,
  "tail_paragraph": ObjectId
}
```

| Field             | Description |
|-------------------|-------------|
| `_id`             | a unique id of the wiki page |
| `title`           | the title of the wiki page |
| `head_paragraph`  | the unique id of the first paragraph in the section |
| `tail_paragraph`  | the unique id of the last paragraph in the section|