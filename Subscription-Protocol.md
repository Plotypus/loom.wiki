# Table of Contents

* [Subscribe](#action-subscribe) — Subscribe to a story or wiki
* [Unsubscribe](#action-unsubscribe) — Unsubscribe from a story or wiki

# Reference

| Action | Description |
|--------|-------------|
| [`subscribe_to_story`](#subscribe_to_story) | Subscribe to a story. |
| [`subscribe_to_wiki`](#subscribe_to_wiki) | Subscribe to a wiki. |
| [`unsubscribe_from_story`](#unsubscribe_from_story) | Unsubscribe from a story. |
| [`unsubscribe_from_wiki`](#unsubscribe_from_wiki) | Unsubscribe from a wiki. |

# Action: Subscribe

## subscribe_to_story

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"subscribe_to_story"` |
| `story_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the request. |
| `event` | `"subscribed_to_story"` |

## subscribe_to_wiki

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"subscribe_to_wiki"` |
| `wiki_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the request. |
| `event` | `"subscribed_to_wiki"` |

# Action: Unsubscribe

## unsubscribe_from_story

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"unsubscribe_from_story"` |
| `story_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the request. |
| `event` | `"unsubscribed_from_story"` |

## unsubscribe_from_wiki

### Request

| Field | Value | Description |
|-------|-------|-------------|
| `message_id` | `int` |
| `action` | `"unsubscribe_from_wiki"` |
| `wiki_id` | `ObjectId` |

### Response

| Field | Value | Description |
|-------|-------|-------------|
| `reply_to_id` | `int` | Returns the `message_id` from the request. |
| `event` | `"unsubscribed_from_wiki"` |