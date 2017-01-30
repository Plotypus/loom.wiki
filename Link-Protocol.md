# Table of Contents

* [Create](#action-create) — Create new links
* [Edit](#action-edit) — Edit existing aliases

# Reference

| Action | Description |
|--------|-------------|
| [`create_link`](#create_link) | Create a new [link](link). |
| [`edit_alias`](#edit_alias) | Edit an existing [alias](alias). |

# Action: Create

## create_link

### Request

```json
{
    "message_id": 1,
    "action": "create_link",
    "story_id": "3827",
    "section_id": "abc123",
    "paragraph_id": "abd",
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

Note: Front-end has to update their link table and update the text in the paragraph.

# Action: Edit

## edit_alias_name

### Request

```json
{
    "message_id": 1,
    "action": "edit_alias_name",
    "alias_id": "abd87",
    "new_name": "Rich Coast"
}
```

### Response

Note: This will change. (Needs new link table)

```json
{
    "reply_to_id": 1,
}
```

