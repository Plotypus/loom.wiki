# Table of Contents

* [Edit](#action-edit) — Edit existing aliases
* [Delete](#action-delete) — Delete an existing link

# Reference

| Action | Description |
|--------|-------------|
| [`change_alias_name`](#change_alias_name) | Change an existing [alias](alias)'s name. |
| [`delete_link`](#delete_link) | Delete an existing [link](link). | 

# Action: Edit

## change_alias_name

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"change_alias_name"` |
| `alias_id` | `ObjectId` |
| `new_name` | `string` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"alias_updated"` |
| `alias_id` | `ObjectId` |
| `new_name` | `string` | 

# Action: Delete

## delete_link

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"delete_link"` |
| `link_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `event` | `"link_deleted"` |
| `link_id` | `ObjectId` |