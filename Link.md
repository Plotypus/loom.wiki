| Field                 | Type | Description |
|-----------------------|------|-------------|
| `_id`                 | ObjectID | a unique ID of the link |
| `text`               | string | the display text for the link |
| `context` | Context | metadata about the link |
| `alias_id` | ObjectID | unique ID of the [[Alias]] | 

Context

| Field                 | Type | Description |
|-----------------------|------|-------------|
| `section_id` | ObjectID | unique ID of the section which Link is located in |
| `paragraph_index` | int | paragraph which Link is located in |
| `text` | string | the text around the link |
