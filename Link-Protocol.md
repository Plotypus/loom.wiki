# Table of Contents

* [Create](#action-create) — Create new links
* [Edit](#action-edit) — Edit existing aliases
* [Delete](#action-delete) — Delete an existing link

# Reference

| Action | Description |
|--------|-------------|
| [`create_link`](#create_link) | Create a new [link](link). |
| [`change_alias_name`](#change_alias_name) | Change an existing [alias](alias)'s name. |
| [`delete_link`](#delete_link) | Delete an existing [link](link). | 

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

## change_alias_name

### Request

```json
{
    "message_id": 1,
    "action": "change_alias_name",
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

# Action: Delete

## delete_link

### Request

```json
{
  "message_id": 1,
  "action": "delete_link",
  "link_id": "lnk837"
}
```

### Response

```json
{
  "reply_to_id": 1,
  "event": "link_deleted"
}
```