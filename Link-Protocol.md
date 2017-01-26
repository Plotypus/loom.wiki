# Table of Contents

* [Create](#action-create) — Create new links

# Reference

| Action | Description |
|--------|-------------|
| [`create_link`](#create_link) | Create a new [link](link). |

# Action: Create

## create_link

### Request

```json
{
    "message_id": 1,
    "action": "create_link",
    "section_id": "abc123",
    "paragraph_index": 3,
    "name": "John Smith",
    "page_id": "xyz987"
}
```

### Response

```json
{
    "reply_to_id": 1,
    "link_id": "lnk75"
}
```

Note: Front-end has to update their link table
