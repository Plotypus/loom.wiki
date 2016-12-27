```json
{
  "_id": ObjectId,
  "title": "Example Wiki Title",
  "description": "Description of example wiki segment.",
  "segments": [
    {...}
  ],
  "pages": [
    {...}
  ],
  "statistics": {...},
  "template_sections": [
    {...}
  ]
}
```

| Field                 | Description |
|-----------------------|-------------|
| `_id`                 | a unique id of the wiki segment |
| `title`               | the title of the wiki segment |
| `description`         | a description of the wiki segment |
| `segments`            | the unique ids (or summaries?) of segments belonging to this segment |
| `pages`               | the unique ids (or summaries?) of pages in the segment |
| `statistics`          | *not yet implemented* |
| `template_sections`   | the unique ids (or summaries?) of template sections for categories |